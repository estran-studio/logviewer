I'm building a feature for an open-source Go CLI tool called **logviewer** — a unified log querying tool that supports Kubernetes, Docker, Splunk, OpenSearch, CloudWatch, and SSH backends. I want you to review a feature plan and give me feedback on the design decisions.

## Context

The tool has a YAML config file with this structure:

```yaml
clients:
  local-machine:
    type: local
  ovh-ssh:
    type: ssh
    options:
      host: ovh

searches:
  json-logs:
    fieldExtraction:
      json: true

contexts:
  my-app:
    client: local-machine
    searchInherit: ["json-logs"]
    search:
      options:
        cmd: 'journalctl -u myapp --since {{.Range.Last}}'  # raw Go template today, ugly
```

The `local` and `ssh` backends already support a `cmd` option in `search.options` that runs a shell command and pipes stdout through the log reader. The problem is the command template currently receives the raw internal `LogSearch` struct, which is not user-friendly.

## Feature: Named Command Templates

The goal is to add a first-class template system so users can reference named command templates in their contexts, with built-in templates shipped inside the binary.

### Proposed config UX

```yaml
# User-defined templates (optional — override built-ins)
templates:
  my-custom-tool:
    cmd: 'mytool query --from {{.Since}} --to {{.Until}} {{param "index"}}'
    description: "Query my internal tool"

contexts:
  cf-worker-api:
    client: local-machine
    searchInherit: ["json-logs"]
    template: wrangler-tail        # new top-level field, like searchInherit
    search:
      options:
        worker: api-worker         # parameters passed into the template

  cf-worker-ovh:
    client: ovh-ssh                # same template, different client (SSH remote)
    searchInherit: ["json-logs"]
    template: wrangler-tail
    search:
      options:
        worker: image-resize-worker
```

### Template variable API

Templates receive a clean `TemplateVars` struct with helper functions. **Crucially, all parameters and filters must be passed through the `shellquote` helper to prevent command injection.**

| Expression | Type | Description |
|---|---|---|
| `{{param "key" \| shellquote}}` | string | Safely quoted value from `search.options.key` |
| `{{filter "key" \| shellquote}}` | string | Safely quoted value of `-f key=...` |
| `{{shellquote .Query}}` | string | The raw search string (e.g. from CLI) |
| `{{.Since}}` | string (RFC3339) | Start time — defaults to 1h ago |
| `{{.Until}}` | string (RFC3339) | End time — defaults to now |
| `{{.Last}}` | string | Raw duration e.g. `"1h"` |
| `{{.Follow}}` | bool | True when `--follow` flag is passed |
| `{{.ClientType}}` | string | Type of client (e.g. `"local"`, `"ssh"`) |
| `{{hasFilter "key"}}` | bool | True if `-f key=...` was passed |

Example built-in template (`wrangler-tail`):
```
wrangler tail {{param "worker" | shellquote}} --format json{{if .Follow}} --once=false{{end}}
```

### Built-in templates

Embedded inside the binary via Go's `//go:embed` — nothing extra to ship with brew/scoop/AUR packages.

Repo layout:
```
pkg/log/templates/
  cloudflare/
    wrangler-tail.yaml
  aws/
    awslogs.yaml
```

Template file format:
```yaml
name: wrangler-tail
description: "Stream Cloudflare Worker logs via wrangler CLI"
requires: ["wrangler"]
cmd: 'wrangler tail {{param "worker" | shellquote}} --format json{{if .Follow}} --once=false{{end}}'
```

### Go implementation plan

**1. Config structs** — new `Template` type and `Templates` map added to `ContextConfig`:
```go
type Template struct {
    Name        string   `yaml:"name"`
    Description string   `yaml:"description"`
    Requires    []string `yaml:"requires,omitempty"`
    Cmd         string   `yaml:"cmd"`
}

type Templates map[string]Template

type SearchContext struct {
    Description   string           `yaml:"description,omitempty"`
    Client        string           `yaml:"client"`
    SearchInherit []string         `yaml:"searchInherit"`
    Template      string           `yaml:"template,omitempty"`  // new
    Search        client.LogSearch `yaml:"search"`
}

type ContextConfig struct {
    Clients   Clients   `yaml:"clients"`
    Searches  Searches  `yaml:"searches"`
    Templates Templates `yaml:"templates"`  // new
    Contexts  Contexts  `yaml:"contexts"`
}
```

**2. Built-in loader** — `pkg/log/templates/loader.go`:
```go
//go:embed cloudflare/*.yaml aws/*.yaml
var builtinFS embed.FS

func LoadBuiltins() (Templates, error)
```

Built-ins are merged into `ContextConfig.Templates` at load time, user-defined templates win on collision.

**3. TemplateVars + renderer** — `pkg/log/templates/render.go`:
```go
type TemplateVars struct {
    Since      string   // RFC3339, default = now - 1h
    Until      string   // RFC3339, default = now
    Last       string   // raw duration string
    Query      string   // native query / search string
    ClientType string   // "local", "ssh", etc.
    Follow     bool
    Size       int
    opts       ty.MI
    fields     ty.MS
}

// FuncMap exposes: 
// - param "key" (returns error if missing)
// - filter "key" 
// - hasFilter "key"
// - shellquote (safely escapes strings for shell execution)
func BuildVars(clientType string, search *client.LogSearch) TemplateVars
func Render(cmdTpl string, vars TemplateVars) (string, error)
```

**4. Validation & Safety**
- **Missing Params:** The `param` helper will return a descriptive error if a required key is missing from `options`, halting execution rather than rendering an empty string.
- **Requires Check:** Before rendering, the system will verify all binaries listed in `requires` are present in the `$PATH`. For `ssh` clients, this check is performed on the local machine (as a proxy for tool availability).

**5. Resolution in `GetSearchContext`** — after existing `searchInherit` merging:
```go
if ctx.Template != "" {
    tpl, ok := cc.Templates[ctx.Template]
    if !ok {
        return SearchContext{}, fmt.Errorf("template %q not found", ctx.Template)
    }
    
    // Check requirements
    for _, req := range tpl.Requires {
        if !isCommandAvailable(req) {
            return SearchContext{}, fmt.Errorf("context requires %q but it was not found in PATH", req)
        }
    }

    vars := templates.BuildVars(client.Type, &mergedSearch)
    cmd, err := templates.Render(tpl.Cmd, vars)
    if err != nil {
        return SearchContext{}, fmt.Errorf("template %q render error: %w", ctx.Template, err)
    }
    mergedSearch.Options["cmd"] = cmd
}
```

The `local` and `ssh` backends need zero changes — they already read `cmd` from options.

## Questions for review

1. Is placing `template` as a top-level field on the context (alongside `searchInherit`) the right level of abstraction, or should it be elsewhere?
2. Is the `TemplateVars` API the right surface to expose — are there missing variables or helpers that would make templates hard to write?
3. Any concerns with resolving templates inside `GetSearchContext` (injecting rendered cmd into options) vs. resolving them in the backend layer?
4. The `requires` field in template files is intended for validation (warn if binary not in PATH) — is this worth implementing or noise?
5. Any edge cases or failure modes in the design you'd flag?
