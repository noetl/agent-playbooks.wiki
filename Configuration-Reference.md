# Configuration Reference

Every field of a `kind: agent` step. All string fields are template-rendered before the step runs.

```yaml
- step: <name>
  tool:
    kind: agent
    framework: claude | claude-code
    model: <model id>
    prompt: <text>
    # ...fields below
```

## Common fields

| Field | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `framework` | `claude` \| `claude-code` | yes | — | Which backend runs the agent. Any other value is rejected. |
| `model` | string | yes | — | Model id, e.g. `claude-sonnet-5-5`. Passed to the API or to `claude --model`. |
| `prompt` | string | yes | — | The user message that starts the run. |
| `system` | string | no | — | `claude`: system prompt. `claude-code`: appended to Claude Code's own (`--append-system-prompt`). |

## `framework: claude` fields

| Field | Type | Required | Default | Meaning |
|---|---|---|---|---|
| `auth` | object | **yes** | — | `{type: api_key, credential: <alias>}`. No `auth:` → the step fails. |
| `tools` | list | no | `[]` | Tools the model may call; see below. |
| `max_turns` | int ≥ 1 | no | `8` | Maximum model calls; the step fails past it. |
| `max_tokens` | int | no | `4096` | `max_tokens` per model call. |
| `temperature` | number | no | API default | Sampling temperature. |
| `endpoint` | URL | no | `https://api.anthropic.com` | Base URL. For tests and API-compatible gateways; requests go to `<endpoint>/v1/messages`. |

### `tools` entries

| Field | Required | Default | Sent to the model | Meaning |
|---|---|---|---|---|
| `name` | yes | — | ✓ | Name the model calls. Must be non-empty. |
| `description` | no | `""` | ✓ | When and why to use the tool. |
| `input_schema` | no | `{type: object, properties: {}}` | ✓ | JSON Schema of the input object. |
| `playbook` | yes, in the CLI | — | ✗ | Tool playbook path, relative to the agent playbook. |

Inside the tool playbook, each top-level key of the model's input is `{{ workload.<key> }}` (non-string values arrive JSON-encoded; `{{` arrives as `{ {`). The tool's answer is the sub-playbook's `final_result`; if it fails, the model gets the error with `is_error: true`.

### Credential aliases (local mode)

`credential: <alias>` reads the environment variable `NOETL_CREDENTIAL_<ALIAS>` — alias upper-cased, every non-alphanumeric character replaced by `_`:

| alias | variable |
|---|---|
| `anthropic` | `NOETL_CREDENTIAL_ANTHROPIC` |
| `gmail-work` | `NOETL_CREDENTIAL_GMAIL_WORK` |

An unset, empty or whitespace-only value stops the step before any network call.

## `framework: claude-code` fields

| Field | Type | Default | Meaning |
|---|---|---|---|
| `claude_bin` | path | `claude` on `PATH` | The Claude Code CLI. Under systemd, set it or include `~/.local/bin` in the unit's `PATH`. |
| `allowed_tools` | list of strings | none | Tools Claude Code may use (`--allowed-tools`): built-ins like `Read`, or MCP tools as `mcp__<server>__<tool>`. Empty means no tools. |
| `mcp_config` | list of paths | none | MCP config files (`--mcp-config`). Always passed with `--strict-mcp-config`, so only these servers load. |
| `workdir` | path | the `noetl` process's | Working directory for Claude Code (file tools resolve against it). |

Refused for `claude-code`: `auth` (the CLI signs in itself) and `tools` (use `allowed_tools` / `mcp_config`). Ignored: `max_turns`, `max_tokens`, `temperature`, `endpoint`.

## Step-level fields that apply

| Field | Applies to | Meaning |
|---|---|---|
| `timeout` | both | `claude`: per-HTTP-request timeout. `claude-code`: whole run; the child is killed. Default 300 s. |
| `executor.requires.tools: [agent]` (playbook level) | both | Makes a `noetl` without `kind: agent` refuse the playbook instead of skipping the step. |

## Step result

The step result is a JSON string; parse it in later steps or read it from `noetl run --json` (`final_result` / `step_results.<step>`).

```json
{
  "text": "…",
  "turns": 2,
  "usage": { "input_tokens": 1073, "output_tokens": 167 },
  "stop_reason": "end_turn",
  "model": "claude-sonnet-5-5"
}
```

`claude-code` adds `"framework": "claude-code"` and `"permission_denials": [...]`. See [Architecture § The step result](Architecture#the-step-result) for where each field comes from.
