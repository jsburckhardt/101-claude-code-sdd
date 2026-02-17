# Module 06: Tools & Permissions

## Learning Objectives

- Understand Claude Code's tool system
- Configure tool permissions with `--allowedTools` and `--disallowedTools`
- Master permission modes for different workflows
- Apply security best practices
- Use sandbox mode safely
- Control tool access with granular patterns

## Prerequisites

- Completed [Module 05: Model Selection](./05-model-selection.md)
- Understanding of file system security

## Overview

Claude Code uses **tools** to interact with your system:
- **Read**: Read files
- **Write**: Create new files
- **Edit**: Modify existing files
- **Bash**: Execute shell commands
- **Glob**: Find files by pattern
- **Grep**: Search file contents
- **Task**: Launch sub-agents
- **WebFetch**: Fetch web content
- **WebSearch**: Search the web

Permission controls determine which tools Claude can use and when it needs approval.

## Default Tools

By default, Claude has access to all built-in tools:

```bash
claude
# Can use: Read, Write, Edit, Bash, Glob, Grep, Task, etc.
```

## Permission Modes

Control how Claude requests permission for tool usage:

### `default` Mode (Ask for Everything)

```bash
claude --permission-mode default
```

- Prompts for approval before each tool use
- Maximum safety, maximum interruption
- Good for: Untrusted directories, learning

### `acceptEdits` Mode (Auto-approve Reads/Edits)

```bash
claude --permission-mode acceptEdits
```

- Auto-approves: Read, Edit operations
- Asks for: Write (new files), Bash commands
- Good for: General development

### `dontAsk` Mode (Auto-deny Unapproved)

```bash
claude --permission-mode dontAsk
```

- Auto-denies tool uses unless explicitly pre-approved in settings
- No prompts — unapproved tools are silently denied
- Good for: CI/CD, automation where only pre-approved tools should run

> **Important**: `dontAsk` does **not** auto-approve everything. It prevents Claude from asking permission and instead auto-denies tools not in the pre-approved list. To pre-approve tools, configure `allowedTools` in your settings.

### `plan` Mode (Plan First, Then Execute)

```bash
claude --permission-mode plan
```

- Claude creates a plan first
- You approve the plan
- Claude executes the approved plan
- Good for: Complex multi-step tasks

### `bypassPermissions` Mode

```bash
claude --permission-mode bypassPermissions
```

Bypasses all permission checks. **Use only in sandboxed or CI/CD environments.**

> ⚠️ **Warning**: This mode skips all safety prompts. Only use this in controlled, sandboxed environments where you trust all operations.

## Controlling Specific Tools

### Allow Only Specific Tools

```bash
# Only allow Read and Grep (no file modifications)
claude --allowedTools Read,Grep

# Only allow safe operations
claude --allowedTools "Read,Glob,Grep"
```

### Disallow Specific Tools

```bash
# Allow everything except Bash
claude --disallowedTools Bash

# Prevent file modifications
claude --disallowedTools "Write,Edit"
```

### Disable All Tools

```bash
# Claude can only reason, not use tools
claude --tools ""
```

## Granular Tool Patterns

Control tools with pattern matching:

### Bash Command Patterns

```bash
# Allow only git commands
claude --allowedTools "Bash(git:*)"

# Allow git and npm
claude --allowedTools "Bash(git:*),Bash(npm:*)"

# Allow specific git commands
claude --allowedTools "Bash(git:status),Bash(git:diff)"
```

### File Path Patterns

```bash
# Allow only reading specific directory
claude --allowedTools "Read(src/**)"

# Prevent modifying tests
claude --disallowedTools "Edit(test/**),Write(test/**)"
```

## Security Best Practices

### 1. Least Privilege Principle

Only grant necessary permissions:

```bash
# Code review: read-only
claude --allowedTools "Read,Grep,Glob"

# Testing: read + execute
claude --allowedTools "Read,Bash(npm:test),Bash(pytest:*)"
```

### 2. Restrict Bash Access

```bash
# Allow only safe commands
claude --allowedTools "Bash(git:*),Bash(npm:*),Bash(pytest:*)"

# Or disallow Bash entirely for pure analysis
claude --disallowedTools Bash
```

### 3. Protect Sensitive Directories

```bash
# Prevent access to secrets
claude --disallowedTools "Read(.env),Read(secrets/**)"

# Prevent modifying production configs
claude --disallowedTools "Edit(config/production/**)"
```

### 4. Use Sandboxing for Untrusted Code

```bash
# Bypass all permissions (DANGEROUS - sandbox only)
claude --dangerously-skip-permissions

# Enable bypass as an option (safer)
claude --allow-dangerously-skip-permissions
```

> **Critical Warning**: Never use `--dangerously-skip-permissions` outside of sandboxed environments (Docker, VMs) with no internet access.

## Practical Permission Configurations

### Configuration 1: Code Review (Read-Only)

```bash
claude \
  --allowedTools "Read,Grep,Glob" \
  --permission-mode default
```

**Use case**: Reviewing code without modification risk

### Configuration 2: Development (Balanced)

```bash
claude \
  --permission-mode acceptEdits \
  --disallowedTools "Bash(rm:*),Bash(sudo:*)"
```

**Use case**: General development with safety checks

### Configuration 3: Automation (Trusted)

```bash
claude \
  --permission-mode dontAsk \
  --allowedTools "Read,Write,Edit,Bash(git:*),Bash(npm:*)"
```

**Use case**: CI/CD scripts in trusted environments

### Configuration 4: Documentation (Write-Heavy)

```bash
claude \
  --allowedTools "Read,Write,Glob" \
  --permission-mode acceptEdits
```

**Use case**: Generating documentation without code execution

## Project-Level Permissions

### .claude/settings.json

```json
{
  "permissionMode": "acceptEdits",
  "allowedTools": ["Read", "Write", "Edit", "Grep", "Glob"],
  "disallowedTools": ["Bash"]
}
```

Now all Claude sessions in this project use these settings:

```bash
cd ~/my-project
claude  # Automatically uses project permissions
```

## Monitoring Tool Usage

### View Tool Usage in Session

```
> What tools have you used in this session?
```

Claude will list all tools used (Read, Write, Bash, etc.)

### Check Permission Settings

```
> What are my current permission settings?
```

## Common Scenarios

### Scenario 1: Safe Code Exploration

```bash
# Explore unfamiliar codebase safely
cd ~/unknown-project
claude --allowedTools "Read,Grep,Glob" --permission-mode default
> Help me understand what this project does
```

### Scenario 2: Refactoring with Guardrails

```bash
# Allow edits but prevent new files or commands
claude --disallowedTools "Write,Bash" --permission-mode acceptEdits
> Refactor auth.js to use async/await
```

### Scenario 3: Documentation Generation

```bash
# Generate docs without code execution risk
claude --allowedTools "Read,Write,Glob" --permission-mode dontAsk
> Generate comprehensive API documentation
```

### Scenario 4: Safe Testing

```bash
# Run tests without code modification
claude \
  --allowedTools "Read,Bash(npm:test),Bash(pytest:*)" \
  --disallowedTools "Write,Edit"
> Run all tests and explain failures
```

## Troubleshooting

### Tool Permission Denied

If Claude can't use a needed tool:

1. **Check allowed tools**:
   ```bash
   # Verify settings
   cat .claude/settings.json
   ```

2. **Explicitly allow the tool**:
   ```bash
   claude --allowedTools "Read,Write,Bash"
   ```

### Too Many Permission Prompts

If you're being asked too often:

```bash
# Use acceptEdits for fewer prompts
claude --permission-mode acceptEdits

# Or dontAsk for trusted projects
claude --permission-mode dontAsk
```

## Hands-On Exercise

Complete these permission scenarios:

1. **Read-only exploration**:
   ```bash
   claude --allowedTools "Read,Grep,Glob" --permission-mode default
   > Analyze the structure of this project
   /exit
   ```

2. **Restricted development**:
   ```bash
   claude --disallowedTools "Bash" --permission-mode acceptEdits
   > Refactor index.js to use ES6 modules
   /exit
   ```

3. **Safe command execution**:
   ```bash
   claude --allowedTools "Bash(git:status),Bash(git:log)" --permission-mode default
   > Show me recent git activity
   /exit
   ```

4. **Project configuration**:
   ```bash
   mkdir -p ~/test-permissions/.claude
   cd ~/test-permissions
   cat > .claude/settings.json << 'EOF'
   {
     "permissionMode": "acceptEdits",
     "disallowedTools": ["Bash"]
   }
   EOF
   claude
   > What permissions am I using?
   /exit
   ```

5. **Plan mode**:
   ```bash
   claude --permission-mode plan
   > Refactor this module and add tests
   # Review the plan, then approve
   /exit
   ```

## Summary

You've learned:
- ✅ Claude Code's tool system
- ✅ Permission modes (default, acceptEdits, dontAsk, plan)
- ✅ Controlling tools with `--allowedTools` and `--disallowedTools`
- ✅ Granular patterns for Bash and file access
- ✅ Security best practices
- ✅ Project-level permission configuration
- ✅ Common permission scenarios

## Next Steps

Continue to **[Module 07: MCP Integration](./07-mcp-integration.md)** to learn how to extend Claude with external tools and data sources.

## Additional Resources

- Full tool list: `claude --help`
- Pattern syntax for Bash: `Bash(command:*)`
- Never use `--dangerously-skip-permissions` in production

---

**Navigation**: [← Model Selection](./05-model-selection.md) | [Index](./00-index.md) | [Next: MCP Integration →](./07-mcp-integration.md)
