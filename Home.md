# agent-playbooks

[agent-playbooks](https://github.com/noetl/agent-playbooks) shows how to use [NoETL](https://github.com/noetl/noetl) as a **local AI agent framework**: Claude agents written as YAML playbooks, run by the `noetl` CLI on your own machine, started by a systemd timer instead of a resident daemon.

**Last refreshed:** 2026-10-16

## Status

| Piece | State |
|---|---|
| `kind: agent` tool, both frameworks | [noetl/tools#112](https://github.com/noetl/tools/pull/112), open |
| CLI local-runtime support | `noetl/cli` branch `feat/local-agent-tool`; its PR opens once the tools release is on crates.io |
| Playbooks in this repo | verified live on 2026-10-16 with a locally built `noetl`: `framework: claude` on an API key and `framework: claude-code` on a Claude subscription |

Until both land in a release, build `noetl` from the branches. See [Tutorial](Tutorial) step 1.

## Pages

| Page | Read it when you want to |
|---|---|
| [Tutorial](Tutorial) | run the inbox triage, write your own agent playbook, schedule it |
| [Architecture](Architecture) | understand how a `kind: agent` step executes, end to end |
| [Configuration Reference](Configuration-Reference) | look up every `kind: agent` field and the step result shape |
| [Security](Security) | know what the agent can and cannot touch, and why |
| [Troubleshooting](Troubleshooting) | decode an error message |

## The two frameworks in one table

| | `framework: claude` | `framework: claude-code` |
|---|---|---|
| Runs | Anthropic Messages API, called from Rust | the official `claude` CLI, headless |
| Billing | API credits | the CLI's signed-in account (Pro/Max included) |
| Who runs tools | NoETL: each tool is a playbook | Claude Code: only `allowed_tools` / `mcp_config` |
| Credential in playbook | `auth: {type: api_key, credential: anthropic}` | none |

## Related

- [noetl/tools wiki](https://github.com/noetl/tools/wiki): the tool registry `kind: agent` is part of
- [noetl/cli wiki](https://github.com/noetl/cli/wiki): the `noetl run --runtime local` runner
