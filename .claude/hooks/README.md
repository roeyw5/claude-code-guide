# Claude Code Hooks

Pre-tool-use hooks that run before Claude executes commands, adding safety guardrails.

## Quick Start

1. Copy the hook scripts to `~/.claude/hooks/`
2. Add the hook configuration to your settings file (see Installation below)
3. Run `/hooks` in Claude Code to check they are listed

## Installation

### Where to Put Hooks

Hooks can be installed at two levels:

| Location | Settings File | Scope |
|----------|--------------|-------|
| **Global (all projects)** | `~/.claude/settings.json` | Applies to every Claude session |
| **Project-specific** | `<project>/.claude/settings.json` | Only applies to that project |

For safety hooks like these, **global installation is recommended**.

### Step 1: Copy Hook Scripts

```bash
mkdir -p ~/.claude/hooks
cp block-dangerous-commands.js ~/.claude/hooks/
cp protect-secrets.js ~/.claude/hooks/
chmod +x ~/.claude/hooks/*.js
```

### Step 2: Configure Settings

Add to `~/.claude/settings.json` (create if it doesn't exist):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/block-dangerous-commands.js"
          }
        ]
      },
      {
        "matcher": "Read|Edit|Write|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node ~/.claude/hooks/protect-secrets.js"
          }
        ]
      }
    ]
  }
}
```

### Hook Matchers

The `matcher` field specifies which tools trigger the hook:

| Matcher | Triggers On |
|---------|-------------|
| `Bash` | Shell command execution |
| `Read` | File reads |
| `Write` | File creation |
| `Edit` | File modifications |
| `Read\|Edit\|Write\|Bash` | Any of these tools |

## Included Hooks

### block-dangerous-commands.js

Blocks destructive bash commands before execution:
- `rm -rf` on home/root directories
- Fork bombs (`:(){:|:&};:`)
- `dd` to disk devices
- `curl | sh` (remote code execution)
- Force push to main/master
- `git reset --hard`

### protect-secrets.js

Prevents reading/modifying/exposing sensitive files:
- `.env` files (allows `.env.example`, `.env.template`)
- SSH keys (`~/.ssh/id_*`)
- AWS/GCP/Azure credentials
- Blocks exfiltration via `curl`, `scp`, `rsync`

## Configuration

Both hooks use `SAFETY_LEVEL` (edit at top of each script):

| Level | Description |
|-------|-------------|
| `critical` | Only catastrophic operations (rm -rf ~, dd, fork bombs) |
| `high` | (default) + risky operations (force push main, secrets) |
| `strict` | + cautionary operations (any force push, sudo rm) |

## Logs

All blocked operations are logged to:
```
~/.claude/hooks-logs/YYYY-MM-DD.jsonl
```

View logs in real-time:
```bash
tail -f ~/.claude/hooks-logs/$(date +%Y-%m-%d).jsonl
```

## How Hooks Work

1. Before Claude runs a tool (e.g., Bash), the hook receives the tool input via stdin as JSON
2. The hook inspects the input and decides whether to block
3. To **block**: exit 0 and print JSON with `"permissionDecision": "deny"` and a reason, inside `hookSpecificOutput`
4. To **raise no objection**: exit 0 with no output or empty JSON. The normal permission checks still apply

Example block response:
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "rm targeting home directory"
  }
}
```

Claude sees the reason and can try another approach. You can also block without JSON: print the reason to stderr and exit with code 2.

> **Note:** The older `{"decision": "block", "reason": "..."}` format is deprecated for `PreToolUse` hooks. If you copied it from an earlier version of this page, switch to the format above.

> **Warning:** Any other exit code, including 1, does **not** block. If a hook crashes, the action goes ahead. To make a failing hook block instead, add `"onFailure": "block"` to its entry in settings (v2.1.295+). The two hooks here catch their own errors, log them, and let the action through.

## Writing Custom Hooks

Hooks are any executable that:
- Reads tool input from stdin (JSON format)
- Outputs a decision to stdout (optional)

Minimal Node.js example:
```javascript
#!/usr/bin/env node
const input = JSON.parse(require('fs').readFileSync(0, 'utf8'));

if (input.tool_input?.command?.includes('dangerous')) {
  console.log(JSON.stringify({
    hookSpecificOutput: {
      hookEventName: 'PreToolUse',
      permissionDecision: 'deny',
      permissionDecisionReason: 'Command contains "dangerous"'
    }
  }));
}
// No output = no objection; normal permission checks apply
```

## Verify Installation

Test that hooks are working with these **safe** commands. Even if the hook fails, these won't cause harm:

### Test block-dangerous-commands.js

| Command | Expected Block Reason |
|---------|----------------------|
| `echo $SECRET_KEY` | echoing secret variable |
| `echo $API_TOKEN` | echoing secret variable |

### Test protect-secrets.js

| Action | Expected Block Reason |
|--------|----------------------|
| `printenv` | Environment dump may expose secrets |
| Ask Claude to read `.env.example` | Should be **allowed** (allowlisted) |
| Ask Claude to read `.env` | Should be **blocked**: .env file contains secrets |

### Verify via logs

After testing, check if blocks were logged:
```bash
tail ~/.claude/hooks-logs/$(date +%Y-%m-%d).jsonl
```

Example log entry:
```json
{"ts":"...","level":"BLOCKED","id":"echo-secret","priority":"high","cmd":"echo $SECRET_KEY",...}
```

If commands execute instead of being blocked, run `/hooks` to see whether the hooks are listed, and check the paths in your `settings.json`.

## Disable

Delete the hook entry from `~/.claude/settings.json` (JSON doesn't support comments). To turn off all hooks temporarily, set `"disableAllHooks": true` in the same file.

## Troubleshooting

**Hook not running?**
- Check the path in settings.json is correct
- Ensure the script is executable (`chmod +x`)
- Verify Node.js is available in PATH

**Too many false positives?**
- Lower the `SAFETY_LEVEL` to `critical`
- Check logs to see what's being blocked
