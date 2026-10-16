# Tutorial

This walks through running the inbox-triage agent in both billing modes, writing an agent playbook of your own, and scheduling it daily. Commands assume Linux with bash.

## 1. Get a `noetl` CLI with `kind: agent`

Until the feature is released, build it from the two branches. You need Rust; the repos pin toolchain 1.99.0.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain 1.99.0
```

```bash
git clone -b feat/local-agent-tool git@github.com:noetl/tools.git && git clone -b feat/local-agent-tool git@github.com:noetl/cli.git
```

The CLI depends on noetl-tools from crates.io; point it at the local clone for this build only:

```bash
cd cli && cargo update --config 'patch.crates-io.noetl-tools.path="../tools"' -p noetl-tools --precise "$(grep -m1 '^version' ../tools/Cargo.toml | cut -d'"' -f2)"
```

```bash
cargo build --release --config 'patch.crates-io.noetl-tools.path="../tools"' && install -m 755 target/release/noetl ~/.local/bin/noetl
```

Check it:

```bash
noetl --version
```

Once the release ships, installing the released `noetl` CLI replaces all of the above; this page will name the version.

## 2. Clone the playbooks

```bash
git clone https://github.com/noetl/agent-playbooks.git ~/projects/agent-playbooks && cd ~/projects/agent-playbooks
```

## 3a. Run with an API key (`framework: claude`)

1. Create a key at console.anthropic.com → **API Keys**. It starts with `sk-ant-api`.
2. Add credits under **Settings → Billing**. API usage is prepaid and separate from any Claude subscription; without credits every call returns `credit balance is too low`.
3. Store the key in a file only you can read. Open `~/.config/noetl/anthropic.key` in an editor and paste the key alone on one line:

   ```bash
   install -d -m 700 ~/.config/noetl && touch ~/.config/noetl/anthropic.key && chmod 600 ~/.config/noetl/anthropic.key
   ```

   Verify the shape without printing it:

   ```bash
   head -c 7 ~/.config/noetl/anthropic.key | grep -q '^sk-ant-' && echo ok || echo "wrong key"
   ```

4. Run:

   ```bash
   NOETL_CREDENTIAL_ANTHROPIC="$(cat ~/.config/noetl/anthropic.key)" noetl run playbooks/inbox-triage/triage_api.yaml --runtime local --set account=work --verbose
   ```

What you should see: the agent calls `list_unread`, the line `🔧 Agent tool list_unread → …/tools/list_unread.yaml` appears, and the step finishes after 2 turns with a list of the messages that need action. A run uses about 1,100 input and 170 output tokens.

## 3b. Run on a Claude subscription (`framework: claude-code`)

1. Install the Claude Code CLI:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. Sign in once, interactively, choosing **Claude account with subscription**:

   ```bash
   ~/.local/bin/claude
   ```

3. Confirm headless mode works:

   ```bash
   echo "Reply with exactly: pong" | ~/.local/bin/claude -p --output-format json | jq '{is_error, result}'
   ```

4. Run:

   ```bash
   noetl run playbooks/inbox-triage/triage_subscription.yaml --runtime local --set account=work --set claude_bin=$HOME/.local/bin/claude --verbose
   ```

Here NoETL fetches the mail in step `fetch` and passes it to Claude in the prompt; Claude gets no tools. The result's `framework` field reads `claude-code`.

## 4. Write your own agent playbook

An agent playbook is an ordinary playbook with a `kind: agent` step. Tools are other playbooks.

**The tool** (`playbooks/weather/tools/forecast.yaml`): the model's input object arrives as `workload.*`; the last step's output is what the model sees.

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: forecast
workload:
  city: ""
workflow:
  - step: start
    next:
      - step: get
  - step: get
    tool:
      kind: http
      method: GET
      url: "https://wttr.in/{{ workload.city }}"
      params:
        format: "3"
```

**The agent** (`playbooks/weather/brief.yaml`):

```yaml
apiVersion: noetl.io/v2
kind: Playbook
metadata:
  name: weather_brief
executor:
  profile: local
  requires:
    tools: [agent]
workflow:
  - step: start
    next:
      - step: brief
  - step: brief
    tool:
      kind: agent
      framework: claude
      model: claude-sonnet-5-5
      prompt: Should I take an umbrella in Berlin and in Paris today?
      max_turns: 4
      auth:
        type: api_key
        credential: anthropic
      tools:
        - name: forecast
          description: Today's weather for one city.
          input_schema:
            type: object
            properties:
              city: { type: string }
            required: [city]
          playbook: tools/forecast.yaml
```

Rules of thumb:

- **Describe tools for the model.** `description` and `input_schema` are all it sees; the `playbook:` binding never reaches it.
- **Keep tool output small.** It is sent back to the model on every later turn. Return sender/subject/snippet, not full message bodies.
- **Set `max_turns`** to the calls you expect plus one or two. The step fails rather than loops past it.
- **Declare `executor.requires.tools: [agent]`** so an older `noetl` refuses the playbook with a clear message instead of skipping the step.

The same agent on a subscription: switch `framework: claude-code`, delete `auth:` and `tools:`, and either fetch the data in earlier steps (as `triage_subscription.yaml` does) or grant Claude Code tools with `allowed_tools` / `mcp_config`. See [Configuration Reference](Configuration-Reference).

## 5. Read a real mailbox

`tools/list_unread.yaml` is a stub so the showcase runs anywhere. Two ways to read real mail:

- **`framework: claude-code` + a Gmail MCP server:** put the server in an MCP config file and grant only its read tools, for example `allowed_tools: [mcp__gmail__search_threads, mcp__gmail__get_thread]`, `mcp_config: [~/.config/noetl/gmail-mcp.json]`.
- **`framework: claude` + `kind: http` tool playbooks** against the Gmail API (`users.messages.list?q=is:unread`, then `users.messages.get`). This needs a per-account OAuth access token. The local runtime does not yet resolve credential aliases for `http` steps the way it does for `agent`; until it does, prefer the MCP route rather than passing tokens with `--set` (visible in the process list).

Three accounts means three aliases or three MCP servers. Name them per account (`gmail-work`, `gmail-personal`, …) so a log line always tells you which mailbox a call touched.

## 6. Run it every morning

```bash
mkdir -p ~/.config/systemd/user && cp systemd/inbox-triage.* ~/.config/systemd/user/
```

```bash
systemctl --user daemon-reload && systemctl --user enable --now inbox-triage.timer
```

- The timer fires at 07:30; `Persistent=true` runs a missed job at the next start.
- The service reads the key file at run time; the unit never contains the key.
- To use the subscription instead, swap the commented `ExecStart` line in `inbox-triage.service`.
- Results: `journalctl --user -u inbox-triage.service`. Next run: `systemctl --user list-timers`.
- To run while you're logged out: `sudo loginctl enable-linger $USER`.

Next: [Architecture](Architecture) explains what happens inside each of these runs.
