# Module 11: Hooks

## Learning Objectives

- Understand Claude Code's hook system
- Configure hooks for lifecycle events
- Create pre and post tool execution hooks
- Implement validation and safety checks
- Use hooks for logging and monitoring
- Build custom automation workflows

## Prerequisites

- Completed [Module 10: Custom Agents](./10-custom-agents.md)
- Basic shell scripting knowledge
- Understanding of event-driven systems

## What are Hooks?

**Hooks** are shell commands that execute in response to Claude Code events. They enable:

- **Validation**: Check conditions before operations
- **Safety**: Prevent dangerous actions
- **Logging**: Record Claude's activities
- **Integration**: Trigger external systems
- **Automation**: Chain workflows together
- **Notifications**: Alert on specific events

### Hook Events

Claude Code supports the following hook events:

- **PreToolUse**: Runs before a tool call is executed (e.g., before `Bash`, `Read`, `Write`)
- **PostToolUse**: Runs after a tool call completes
- **Notification**: Runs on notifications and status updates
- **Stop**: Runs when the agent stops (end of turn or session)

> **Important**: These are the actual event names used in Claude Code v2.1.42. Earlier documentation or community references may use different names (such as `pre-tool-call-hook` or `session-start-hook`). Always use the event names listed above when configuring hooks.

## Configuring Hooks

### Settings File Configuration

Hooks are configured in `.claude/settings.json` (project-level) or `~/.claude/settings.json` (user-level) under the `"hooks"` key. Each hook event maps to an array of hook definitions, where each definition specifies a `matcher` (optional, to filter by tool name) and a `command` to run.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./.claude/hooks/pre-bash.sh"
      },
      {
        "matcher": "Write",
        "command": "./.claude/hooks/pre-write.sh"
      }
    ],
    "PostToolUse": [
      {
        "command": "./.claude/hooks/post-tool-log.sh"
      }
    ],
    "Stop": [
      {
        "command": "./.claude/hooks/on-stop.sh"
      }
    ]
  }
}
```

> **Note**: When no `matcher` is specified, the hook runs for all tool calls of that event type. The `matcher` field filters by tool name (e.g., `"Bash"`, `"Write"`, `"Read"`, `"Edit"`).

### How Hook Data is Passed

> **Important**: Hooks do **not** receive data as positional shell parameters (`$1`, `$2`, `$3`). Instead, Claude Code passes context to hook commands via **stdin as JSON**. Your hook script must read from stdin to access details about the tool call, arguments, and results.

Example of reading hook input in a script:

```bash
#!/bin/bash
# Read the JSON payload from stdin
INPUT=$(cat)

# Parse fields using jq
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')
```

The JSON structure varies by event type, but typically includes fields such as `tool_name` and `tool_input` for `PreToolUse`/`PostToolUse` events.

## Creating Hooks

### Example 1: Pre-Tool Validation (PreToolUse)

Prevent certain operations before they execute:

`.claude/hooks/pre-bash.sh`:

```bash
#!/bin/bash
# PreToolUse hook: Validate Bash commands before execution
# Data is received via stdin as JSON

INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

# Prevent deleting important files
if echo "$TOOL_INPUT" | grep -q "rm -rf"; then
  echo "BLOCKED: Dangerous rm -rf command detected"
  exit 1
fi

# Prevent modifying production config
if echo "$TOOL_INPUT" | grep -q "config/production"; then
  echo "BLOCKED: Cannot modify production configuration"
  exit 1
fi

# Log allowed tool calls
echo "Allowing: $TOOL_NAME" >> .claude/hooks.log
exit 0
```

Make it executable:

```bash
chmod +x .claude/hooks/pre-bash.sh
```

Configure in `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./.claude/hooks/pre-bash.sh"
      }
    ]
  }
}
```

### Example 2: Post-Tool Logging (PostToolUse)

Log all tool executions:

`.claude/hooks/post-tool-log.sh`:

```bash
#!/bin/bash
# PostToolUse hook: Log tool execution
# Data is received via stdin as JSON

INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

# Log to file
echo "[$TIMESTAMP] $TOOL_NAME executed" >> .claude/tool-log.txt

exit 0
```

### Example 3: Stop Notification (Stop)

Run a command when the agent finishes:

`.claude/hooks/on-stop.sh`:

```bash
#!/bin/bash
# Stop hook: Notify when agent stops

PROJECT_DIR=$(pwd)

echo "Claude session ended in $PROJECT_DIR"

# Check if in git repository
if git rev-parse --git-dir > /dev/null 2>&1; then
  BRANCH=$(git branch --show-current)
  echo "Git branch: $BRANCH"
fi

# Display project info
if [ -f "package.json" ]; then
  PROJECT_NAME=$(jq -r '.name' package.json 2>/dev/null || echo "unknown")
  echo "Project: $PROJECT_NAME"
fi

exit 0
```

## Hook Input (stdin JSON)

Hooks receive context via stdin as JSON. The exact fields depend on the event type:

### PreToolUse

```bash
#!/bin/bash
# Read JSON from stdin
INPUT=$(cat)

# Available fields (typical):
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name')       # e.g., "Bash", "Read", "Write"
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input')      # Tool arguments as JSON
```

### PostToolUse

```bash
#!/bin/bash
INPUT=$(cat)

TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name')        # Name of the tool
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input')      # Tool arguments
# Response/result data may also be included
```

### Notification

```bash
#!/bin/bash
INPUT=$(cat)

# Notification-specific fields from the JSON payload
```

### Stop

```bash
#!/bin/bash
INPUT=$(cat)

# Stop-specific fields from the JSON payload
# Useful for cleanup, summary, or notification tasks
```

> **Tip**: Use `jq` to safely parse the JSON input. If `jq` is not available, you can also use Python: `echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_name',''))"`.

## Hook Exit Codes

Hooks can control execution flow:

- **Exit 0**: Success, continue normally
- **Exit 1**: Block the operation (for `PreToolUse` hooks -- the tool call will not execute)
- **Exit 2**: Error reported but execution may continue

> **Note**: Blocking via exit code 1 is most meaningful for `PreToolUse` hooks. For `PostToolUse`, `Notification`, and `Stop` hooks, the operation has already occurred.

Example:

```bash
#!/bin/bash
INPUT=$(cat)
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

# Block dangerous operations
if echo "$TOOL_INPUT" | grep -q "sudo"; then
  echo "BLOCKED: sudo commands not allowed"
  exit 1  # Block the operation
fi

echo "Approved"
exit 0  # Allow the operation
```

## Practical Hook Examples

### Example 1: Git Safety Hook

Prevent force pushes to main:

```bash
#!/bin/bash
# .claude/hooks/git-safety.sh
# PreToolUse hook for Bash -- reads input from stdin

INPUT=$(cat)
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

# Block force push to main/master
if echo "$TOOL_INPUT" | grep -q "git push" && \
   echo "$TOOL_INPUT" | grep -q "\-\-force" && \
   (echo "$TOOL_INPUT" | grep -q "main" || echo "$TOOL_INPUT" | grep -q "master"); then
  echo "BLOCKED: Force push to main/master is not allowed"
  echo "Use a different branch or remove --force"
  exit 1
fi

exit 0
```

Configure it:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./.claude/hooks/git-safety.sh"
      }
    ]
  }
}
```

### Example 2: File Protection Hook

Protect sensitive files:

```bash
#!/bin/bash
# .claude/hooks/file-protection.sh
# PreToolUse hook for Write/Edit -- reads input from stdin

INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

PROTECTED_PATTERNS=(
  ".env"
  "secrets.json"
  "config/production.yaml"
)

# Check if modifying protected files
for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if echo "$TOOL_INPUT" | grep -q "$pattern"; then
    echo "BLOCKED: Cannot modify protected file matching: $pattern"
    echo "These files should be edited manually with caution"
    exit 1
  fi
done

exit 0
```

Configure it:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "./.claude/hooks/file-protection.sh"
      },
      {
        "matcher": "Edit",
        "command": "./.claude/hooks/file-protection.sh"
      }
    ]
  }
}
```

### Example 3: Audit Logging Hook

Comprehensive audit trail:

```bash
#!/bin/bash
# .claude/hooks/audit-log.sh
# PostToolUse hook -- reads input from stdin

INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty')
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty' | head -c 200)
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
LOG_FILE=".claude/audit.log"
USER=$(whoami)

# Create audit log entry
LOG_ENTRY="[$TIMESTAMP] USER=$USER TOOL=$TOOL_NAME INPUT=${TOOL_INPUT}"
echo "$LOG_ENTRY" >> "$LOG_FILE"

exit 0
```

### Example 4: Integration Hook (Slack Notification)

Trigger external systems:

```bash
#!/bin/bash
# .claude/hooks/slack-notify.sh
# PostToolUse hook for Bash -- reads input from stdin

INPUT=$(cat)
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')
WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

# Notify on deployments
if echo "$TOOL_INPUT" | grep -q "deploy"; then
  curl -s -X POST "$WEBHOOK_URL" \
    -H 'Content-Type: application/json' \
    -d "{\"text\":\"Claude initiated deployment in $(pwd)\"}"
fi

# Notify on git pushes
if echo "$TOOL_INPUT" | grep -q "git push"; then
  BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
  curl -s -X POST "$WEBHOOK_URL" \
    -H 'Content-Type: application/json' \
    -d "{\"text\":\"Claude pushed changes to branch: $BRANCH\"}"
fi

exit 0
```

### Example 5: Test Enforcement Hook

Require tests to pass before committing:

```bash
#!/bin/bash
# .claude/hooks/test-enforcement.sh
# PreToolUse hook for Bash -- reads input from stdin

INPUT=$(cat)
TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

# Require tests before commits
if echo "$TOOL_INPUT" | grep -q "git commit"; then
  echo "Running tests before commit..."

  if npm test &>/dev/null; then
    echo "All tests passed"
    exit 0
  else
    echo "BLOCKED: Tests must pass before committing"
    echo "Fix failing tests or use 'git commit --no-verify' to bypass"
    exit 1
  fi
fi

exit 0
```

## Hook Configuration Patterns

### Project-Wide Hooks

`.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "command": "./.claude/hooks/validate.sh"
      }
    ],
    "PostToolUse": [
      {
        "command": "./.claude/hooks/log.sh"
      }
    ],
    "Stop": [
      {
        "command": "./.claude/hooks/summary.sh"
      }
    ]
  }
}
```

### User-Global Hooks

`~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "command": "~/.claude/hooks/global-safety.sh"
      }
    ],
    "PostToolUse": [
      {
        "command": "~/.claude/hooks/global-audit.sh"
      }
    ]
  }
}
```

### Multiple Hooks per Event

You can register multiple hooks for the same event. They run in the order listed:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "./.claude/hooks/git-safety.sh"
      },
      {
        "matcher": "Bash",
        "command": "./.claude/hooks/test-enforcement.sh"
      },
      {
        "matcher": "Write",
        "command": "./.claude/hooks/file-protection.sh"
      }
    ]
  }
}
```

### Conditional Logic Inside Hooks

Check conditions within your hook script:

```bash
#!/bin/bash
# Only run certain checks in CI environment
if [ -z "$CI" ]; then
  exit 0  # Skip in non-CI
fi

INPUT=$(cat)
# CI-specific logic
echo "Running in CI environment"
# ... validation logic ...
```

## Testing Hooks

### Test Hook Execution

Create a test hook:

```bash
mkdir -p .claude/hooks

cat > .claude/hooks/test.sh << 'EOF'
#!/bin/bash
INPUT=$(cat)
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // "unknown"')
echo "Hook triggered for tool: $TOOL_NAME"
echo "Raw input: $INPUT" >> .claude/hook-debug.log
exit 0
EOF

chmod +x .claude/hooks/test.sh
```

Configure it:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "command": "./.claude/hooks/test.sh"
      }
    ]
  }
}
```

Run Claude and observe hook execution:

```bash
claude
> Read README.md
# Hook should trigger before reading
```

Check the debug log:

```bash
cat .claude/hook-debug.log
```

### Debug Hooks

To troubleshoot hooks, log the raw stdin JSON to a file so you can inspect exactly what Claude Code sends:

```bash
#!/bin/bash
# Debug hook: log everything
INPUT=$(cat)
echo "$(date): $INPUT" >> .claude/hook-debug.log
exit 0
```

## Best Practices

### 1. Keep Hooks Fast

Hooks run synchronously and block operations:

```bash
#!/bin/bash
INPUT=$(cat)

# BAD: Slow operation
# sleep 5

# GOOD: Quick validation
if echo "$INPUT" | jq -r '.tool_input' | grep -q "dangerous-pattern"; then
  exit 1
fi
```

### 2. Handle Errors Gracefully

```bash
#!/bin/bash
set -e  # Exit on error

# Trap errors
trap 'echo "Hook error occurred" >> .claude/hooks-error.log' ERR

INPUT=$(cat)
# Your hook logic
```

### 3. Log to Files, Not Stdout

```bash
#!/bin/bash
INPUT=$(cat)

# Log to file for debugging
echo "Hook executed: $(echo "$INPUT" | jq -r '.tool_name')" >> .claude/hooks.log

# Only output user-facing messages when blocking
```

### 4. Always Read stdin

Even if your hook does not need the input data, you should consume stdin to avoid broken pipe issues:

```bash
#!/bin/bash
cat > /dev/null  # Drain stdin even if unused

# Your simple hook logic here
echo "Hook ran" >> .claude/hooks.log
exit 0
```

### 5. Make Hooks Idempotent

```bash
#!/bin/bash
# Can be run multiple times safely
mkdir -p .claude/logs  # -p makes it idempotent
```

## Hands-On Exercise

Complete these hook tasks:

1. **Create a simple logging hook (PostToolUse)**:
   ```bash
   mkdir -p .claude/hooks

   cat > .claude/hooks/log.sh << 'EOF'
   #!/bin/bash
   INPUT=$(cat)
   TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // "unknown"')
   echo "[$(date)] Tool executed: $TOOL_NAME" >> .claude/tool.log
   exit 0
   EOF

   chmod +x .claude/hooks/log.sh

   cat > .claude/settings.json << 'EOF'
   {
     "hooks": {
       "PostToolUse": [
         {
           "command": "./.claude/hooks/log.sh"
         }
       ]
     }
   }
   EOF

   claude
   > Read README.md
   /exit

   cat .claude/tool.log
   ```

2. **Create a safety hook (PreToolUse)**:
   ```bash
   cat > .claude/hooks/safety.sh << 'EOF'
   #!/bin/bash
   INPUT=$(cat)
   TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

   if echo "$TOOL_INPUT" | grep -q "rm -rf /"; then
     echo "BLOCKED: Dangerous command detected"
     exit 1
   fi

   exit 0
   EOF

   chmod +x .claude/hooks/safety.sh

   cat > .claude/settings.json << 'EOF'
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "command": "./.claude/hooks/safety.sh"
         }
       ]
     }
   }
   EOF
   ```

3. **Create a stop notification hook (Stop)**:
   ```bash
   cat > .claude/hooks/on-stop.sh << 'EOF'
   #!/bin/bash
   cat > /dev/null  # Drain stdin
   echo "Claude session ended in $(pwd)"
   if git rev-parse --git-dir > /dev/null 2>&1; then
     echo "Branch: $(git branch --show-current)"
   fi
   exit 0
   EOF

   chmod +x .claude/hooks/on-stop.sh

   cat > .claude/settings.json << 'EOF'
   {
     "hooks": {
       "Stop": [
         {
           "command": "./.claude/hooks/on-stop.sh"
         }
       ]
     }
   }
   EOF

   claude
   /exit
   ```

4. **Test hook blocking (PreToolUse)**:
   ```bash
   cat > .claude/hooks/block-test.sh << 'EOF'
   #!/bin/bash
   INPUT=$(cat)
   TOOL_INPUT=$(echo "$INPUT" | jq -r '.tool_input // empty')

   if echo "$TOOL_INPUT" | grep -q "echo test"; then
     echo "BLOCKED for testing purposes"
     exit 1
   fi
   exit 0
   EOF

   chmod +x .claude/hooks/block-test.sh

   cat > .claude/settings.json << 'EOF'
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "command": "./.claude/hooks/block-test.sh"
         }
       ]
     }
   }
   EOF

   claude
   > Run: echo test
   # Should be blocked by hook
   /exit
   ```

## Summary

You've learned:
- What hooks are and their purposes
- The four hook events: `PreToolUse`, `PostToolUse`, `Notification`, `Stop`
- How hooks receive data via stdin as JSON (not positional parameters)
- Configuring hooks in `.claude/settings.json` with matchers
- Hook exit codes for controlling execution flow
- Practical examples (safety, logging, integration, testing)
- Best practices for hook development

## Next Steps

Continue to **[Module 12: Advanced Features](./12-advanced-features.md)** to master professional Claude Code techniques.

## Additional Resources

- Hook scripts directory: `.claude/hooks/`
- Configuration location: `.claude/settings.json` (project) or `~/.claude/settings.json` (user)
- Use `jq` for parsing JSON stdin in hook scripts
- Exit 0 to allow, exit 1 to block (PreToolUse only)

---

**Navigation**: [< Custom Agents](./10-custom-agents.md) | [Index](./00-index.md) | [Next: Advanced Features >](./12-advanced-features.md)
