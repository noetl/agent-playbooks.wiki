# Troubleshooting

Errors in the order you are likely to meet them. Each was seen during the 2026-10-16 verification runs.

| Message | Cause | Fix |
|---|---|---|
| `requires tool 'agent' which is not supported by local runtime` | `noetl` binary predates `kind: agent` | Build from the branches ([Tutorial §1](Tutorial#1-get-a-noetl-cli-with-kind-agent)) or upgrade. |
| `agent step needs an auth: block` / `agent requires an auth: block` | `framework: claude` without `auth:` | Add `auth: {type: api_key, credential: anthropic}`. |
| `credential alias 'anthropic' is not set or empty; local mode reads it from $NOETL_CREDENTIAL_ANTHROPIC` | variable unset, empty, or the key file is missing (`$(cat missing)` is empty) | Create `~/.config/noetl/anthropic.key`; set the variable in the **same** command or shell as `noetl run`. Commands in separate terminals don't share exports. |
| `Anthropic API returned 401: invalid x-api-key` | the value isn't an API key | Check: `head -c 7 ~/.config/noetl/anthropic.key` must be `sk-ant-`. A pasted `export …=` line, quotes, or another secret all fail here. |
| `Anthropic API returned 400: Your credit balance is too low …` | valid key, no prepaid credits | Console → **Settings → Billing**. A Pro/Max subscription does not cover API calls; use `framework: claude-code` to run on it instead. |
| `Anthropic API returned 404 …` mentioning the model | model id not available to your account | Change `model:` (or `--set model=…` in the showcase playbooks). |
| `agent did not finish within max_turns=N` | the model kept calling tools | Raise `max_turns` a little, or make tool output more decisive / smaller. Run with `--verbose` to see each tool call. |
| `cannot start 'claude' (…); install the Claude Code CLI or set claude_bin` | CLI not on `PATH` (common under systemd) | `curl -fsSL https://claude.ai/install.sh \| bash`, then `--set claude_bin=$HOME/.local/bin/claude` or fix the unit's `PATH`. |
| `claude-code run failed: Failed to authenticate: OAuth session expired …` | the CLI's sign-in lapsed | Run `~/.local/bin/claude` interactively and sign in again. |
| `framework claude-code uses the claude CLI's own sign-in; remove auth:` | `auth:` on a claude-code step | Delete `auth:`. |
| `framework claude-code runs its own tools; use allowed_tools / mcp_config` | `tools:` on a claude-code step | Use `framework: claude` for NoETL-run tools, or grant Claude Code tools with `allowed_tools`. |
| Execution timed out | `claude-code` run exceeded `timeout` (300 s default) | Raise the step `timeout`, or give the prompt less to do. |

## Seeing what happened

- `--verbose` prints `🤖 Agent: …`, each `🔧 Agent tool <name> → <playbook>`, and `Agent finished after N turn(s)`.
- `--json` prints the run envelope; the agent's result is in `final_result` / `step_results.<step>`.
- Under systemd: `journalctl --user -u inbox-triage.service`.
