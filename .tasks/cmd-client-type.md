# Task: Template System for External Command Integration

## Goal
Add a first-class `template` field to contexts that lets users reference named
command templates — either built-in (shipped inside the binary) or user-defined
in their config. Templates make it easy to integrate any external CLI tool with
logviewer without writing Go code, and without the complexity of raw Go templates
in config values.

## Config UX

```yaml
# User-defined templates (optional — override or extend built-ins)
templates:
  my-custom-tool:
    cmd: 'mytool query --from {{.Since}} --to {{.Until}} {{param "index" | shellquote}}'
    description: "Query my internal tool"

contexts:
  cf-worker-api:
    client: local-machine          # local or ssh — template works on both
    searchInherit: ["json-logs"]
    template: wrangler-tail        # top-level field, like searchInherit
    search:
      options:
        worker: api-worker         # parameters injected into template

  cf-worker-ovh:
    client: ovh-ssh                # same template, runs on remote machine via SSH
    searchInherit: ["json-logs"]
    template: wrangler-tail
    search:
      options:
        worker: image-resize-worker
```

`template` drives how the command is built — structural, same level as `searchInherit`.
`search.options` holds runtime parameters passed into the template (not cmd logic).

## Template variable API

Templates receive a clean `TemplateVars` object — NOT the raw `LogSearch` struct.

| Expression | Type | Description |
|---|---|---|
| `{{param "key" \| shellquote}}` | string | Shell-safe value from `search.options.key` — errors if key missing |
| `{{.Since}}` | string (RFC3339) | Start time — default: 1h ago |
| `{{.Until}}` | string (RFC3339) | End time — default: now |
| `{{.Last}}` | string | Raw duration string e.g. `"1h"` (when `--last` used) |
| `{{.Follow}}` | bool | True when `--follow` is passed |
| `{{.Size}}` | int | Value of `--size`, 0 = unlimited |
| `{{filter "level" \| shellquote}}` | string | Shell-safe value of `-f level=...`, empty if not set |
| `{{hasFilter "level"}}` | bool | True if `-f level=...` was passed |

### Security: `shellquote` is mandatory for user values
`param` and `filter` return raw strings. Always pipe through `shellquote` when
interpolating into shell commands to prevent command injection. `.Since`, `.Until`,
`.Last`, `.Size`, `.Follow` are internally typed and safe without quoting.

### `param` errors on missing key
`param "key"` halts template rendering with a descriptive error if the key is
absent from `search.options`. Silent empty strings in shell commands are dangerous
(e.g. `wrangler tail ` with no worker name fails cryptically).

Template example (wrangler-tail):
```
wrangler tail {{param "worker" | shellquote}} --format json{{if .Follow}} --once=false{{end}}
```

Template example (curl-based GraphQL):
```
curl -sf -X POST https://api.cloudflare.com/client/v4/graphql
  -H "Authorization: Bearer {{param "token" | shellquote}}"
  -H "Content-Type: application/json"
  -d "{\"query\":\"{ viewer { zones(filter:{zoneTag:\\\"{{param \\\"zone\\\"}}\\\") {
        firewallEventsAdaptive(limit:{{.Size}},
          filter:{datetime_geq:\\\"{{.Since}}\\\",datetime_leq:\\\"{{.Until}}\\\"}) {
          datetime action clientIP uri
        }
      } } }}\"}"
  | jq -r '.data.viewer.zones[0].firewallEventsAdaptive[] |
      [.datetime, .action, .clientIP, .uri] | @tsv'
```

## Built-in templates

Embedded inside the binary via `//go:embed` — nothing extra ships, works with
existing brew/scoop/AUR pipeline.

### Repo structure
```
pkg/log/templates/
  cloudflare/
    wrangler-tail.yaml
  aws/
    awslogs.yaml
  README.md    ← index of built-in templates with requirements
```

### Template file format
```yaml
name: wrangler-tail
description: "Stream Cloudflare Worker logs via wrangler CLI"
requires: ["wrangler"]
cmd: 'wrangler tail {{param "worker" | shellquote}} --format json{{if .Follow}} --once=false{{end}}'
```

## Implementation plan

### Step 1 — Config struct
`pkg/log/client/config/config.go`:
- Add `Template string` to `SearchContext` alongside `SearchInherit`
- Add `Templates` map (top-level, same as `Searches`) to `ContextConfig`
- Merge user templates during multi-file config load (user wins over built-ins)

```go
type SearchContext struct {
    Description   string           `yaml:"description,omitempty"`
    Client        string           `yaml:"client"`
    SearchInherit []string         `yaml:"searchInherit"`
    Template      string           `yaml:"template,omitempty"`  // new
    Search        client.LogSearch `yaml:"search"`
    Prompt        PromptConfig     `yaml:"prompt,omitempty"`
}

type Template struct {
    Name        string   `yaml:"name"`
    Description string   `yaml:"description"`
    Requires    []string `yaml:"requires,omitempty"`
    Cmd         string   `yaml:"cmd"`
}

type Templates map[string]Template

type ContextConfig struct {
    Clients   `yaml:"clients"`
    Searches  `yaml:"searches"`
    Templates `yaml:"templates"`   // new
    Contexts  `yaml:"contexts"`
}
```

### Step 2 — Built-in template loader
New file: `pkg/log/templates/loader.go`

```go
//go:embed cloudflare/*.yaml aws/*.yaml
var builtinFS embed.FS

func LoadBuiltins() (Templates, error)  // parses all embedded yaml files
```

Built-ins are loaded at startup and merged into `ContextConfig.Templates` with
user-defined templates taking precedence (same merge pattern as searches/clients).

### Step 3 — TemplateVars + renderer
New file: `pkg/log/templates/render.go`

```go
type TemplateVars struct {
    Since  string   // RFC3339, default = now - 1h
    Until  string   // RFC3339, default = now
    Last   string   // raw duration string
    Follow bool
    Size   int
    opts   ty.MI    // internal — accessed via param helper
    fields ty.MS    // internal — accessed via filter/hasFilter helpers
}

// FuncMap:
// param "key"       → opts.GetString("key"), error if missing
// filter "key"      → fields["key"]
// hasFilter "key"   → fields["key"] != ""
// shellquote        → shell-escapes a string (uses go-shellquote or shlex)

func BuildVars(search *client.LogSearch) TemplateVars
func Render(cmdTpl string, vars TemplateVars) (string, error)
```

### Step 4 — Resolution in GetSearchContext
`pkg/log/client/config/config.go` — `GetSearchContext`:

```go
// After existing searchInherit merging:
if ctx.Template != "" {
    tpl, ok := cc.Templates[ctx.Template]
    if !ok {
        return SearchContext{}, fmt.Errorf("template %q not found", ctx.Template)
    }

    // requires check: hard error for local, warning for ssh (can't verify remote PATH)
    clientType := cc.Clients[ctx.Client].Type
    for _, req := range tpl.Requires {
        if !isCommandAvailable(req) {
            if clientType == "ssh" {
                log.Warnf("template %q requires %q which was not found locally (may still be available on the remote)", ctx.Template, req)
            } else {
                return SearchContext{}, fmt.Errorf("template %q requires %q but it was not found in PATH", ctx.Template, req)
            }
        }
    }

    vars := templates.BuildVars(&mergedSearch)
    cmd, err := templates.Render(tpl.Cmd, vars)
    if err != nil {
        return SearchContext{}, fmt.Errorf("template %q render error: %w", ctx.Template, err)
    }
    mergedSearch.Options["cmd"] = cmd
}
```

The `local` and `ssh` backends need zero changes — they already read `cmd` from options.

### Step 5 — Initial built-in templates
Start with 2 well-tested examples:
- `cloudflare/wrangler-tail.yaml` — `wrangler tail`
- `aws/awslogs.yaml` — `aws logs tail` (CloudWatch via CLI)

### Step 6 — Tests
- `TestLoadBuiltins` — all embedded files parse without error
- `TestBuildVars` — time range defaults (1h ago / now) and override from LogSearch
- `TestRender` — param/filter/shellquote helpers, error on missing param
- `TestRender_ShellInjection` — param with shell metacharacters is safely quoted
- `TestGetSearchContext_WithTemplate` — end-to-end: context with template → cmd injected
- `TestGetSearchContext_TemplateMissing` — clear error when template name not found
- `TestGetSearchContext_RequiresMissing_Local` — hard error when binary not in PATH (local)
- `TestGetSearchContext_RequiresMissing_SSH` — warning only (not error) for SSH client

## What does NOT change
- `local` backend — reads `cmd` from options, unchanged
- `ssh` backend — same
- Existing contexts using raw `cmd` in `search.options` — still works, template is opt-in

## Scope boundaries
- **In scope:** template resolution, TemplateVars, shellquote, built-in embed, user-defined templates, requires validation
- **Out of scope (v1):** template composition (inheriting another template), template validation CLI command, Windows path differences in template commands
