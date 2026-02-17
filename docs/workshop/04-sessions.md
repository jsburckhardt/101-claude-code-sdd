# Module 04: Sessions

## Learning Objectives

- Understand Claude Code session management
- Resume previous conversations with `--resume`
- Continue the most recent session with `--continue`
- Fork sessions for experimentation
- Manage session history
- Link sessions to pull requests

## Prerequisites

- Completed [Module 03: Print Mode](./03-print-mode.md)
- Understanding of interactive and print modes

## Overview

Sessions in Claude Code preserve conversation history, allowing you to:
- Return to complex tasks after interruption
- Build on previous work across multiple terminal sessions
- Experiment with different approaches without losing progress
- Maintain context for long-running projects

## How Sessions Work

Every interactive conversation is automatically saved as a session:

```bash
claude
> Help me build a web server
[conversation happens...]
> /exit
```

This conversation is saved with a unique session ID.

## Session Storage

Sessions are stored in:
- **Location**: `~/.claude/sessions/`
- **Format**: JSON files with session IDs
- **Contents**: Full conversation history, file operations, settings

View your sessions directory:

```bash
ls -la ~/.claude/sessions/
```

## Continuing the Most Recent Session

Use `--continue` (or `-c`) to resume your last conversation:

```bash
claude --continue
```

This automatically finds and resumes your most recent session in the current directory.

### Example Workflow

```bash
# Day 1: Start working on a feature
claude
> Create a REST API for user management
> Add authentication
> /exit

# Day 2: Continue where you left off
claude --continue
> Now add rate limiting to the API
```

Claude remembers everything from Day 1!

## Resuming Specific Sessions

### Resume by Session ID

```bash
claude --resume abc123def456
```

### Interactive Session Picker

Run `--resume` without an ID to browse sessions:

```bash
claude --resume
```

You'll see an interactive list:

```
Select a session to resume:
1. [2024-02-15] Building user auth API (abc123)
2. [2024-02-14] Refactoring database layer (def456)
3. [2024-02-13] Setting up CI/CD pipeline (ghi789)

Enter selection (or search term):
```

### Search for Sessions

```bash
claude --resume "auth API"
```

Filters sessions matching "auth API" and shows the picker.

## Forking Sessions

Create a new branch from an existing session:

```bash
claude --resume abc123 --fork-session
```

This:
- Loads all context from session `abc123`
- Creates a new session ID
- Allows experimentation without affecting the original

### Example: Trying Alternative Approaches

```bash
# Original approach
claude
> Build a caching layer using Redis
[develops Redis solution...]
> /exit

# Try an alternative without losing original work
claude --continue --fork-session
> Actually, let's try using Memcached instead
[develops Memcached solution...]
```

Now you have two sessions: one with Redis, one with Memcached.

## Linking Sessions to Pull Requests

Associate sessions with GitHub pull requests:

```bash
claude --from-pr 123
```

This resumes the session linked to PR #123.

### Creating PR-Linked Sessions

When creating a PR from a Claude session:

```
> Create a pull request for these changes
```

Claude can link the session to the PR automatically.

### Browse PR Sessions

```bash
claude --from-pr
```

Shows an interactive picker of PR-linked sessions.

### Search PR Sessions

```bash
claude --from-pr "authentication"
```

## Session IDs

### View Current Session ID

In an interactive session:

```
> What's the current session ID?
```

### Specify Custom Session ID

```bash
claude --session-id 550e8400-e29b-41d4-a716-446655440000
```

The session ID must be a valid UUID.

## Session Persistence in Print Mode

By default, print mode creates sessions:

```bash
claude -p "Build me a script"
```

This creates a session you can resume later.

### Disable Session Persistence

For ephemeral queries:

```bash
claude -p "Quick question" --no-session-persistence
```

No session is created or saved.

## Managing Sessions

### Viewing Session Details

```bash
cat ~/.claude/sessions/abc123def456.json
```

Shows the full session data (JSON format).

### Deleting Old Sessions

```bash
# Delete sessions older than 30 days
find ~/.claude/sessions/ -type f -mtime +30 -delete
```

### Exporting Sessions

```bash
cp ~/.claude/sessions/abc123.json ~/backup/
```

## Best Practices

### 1. Name Your Sessions Meaningfully

Start sessions with clear context:

```bash
claude
> I'm working on implementing OAuth2 authentication for our API
```

This makes sessions easier to find later.

### 2. Use Continue for Recent Work

```bash
# Always use --continue for your most recent work
claude --continue
```

### 3. Fork for Experiments

When trying something risky:

```bash
claude --continue --fork-session
> Let's try a completely different approach
```

### 4. Link Important Sessions to PRs

```bash
> Create a PR for these changes
```

Makes it easy to return to PR-related work.

### 5. Clean Up Old Sessions

Periodically delete unused sessions:

```bash
# Preview what would be deleted
find ~/.claude/sessions/ -type f -mtime +90

# Delete sessions older than 90 days
find ~/.claude/sessions/ -type f -mtime +90 -delete
```

## Session Settings

Each session preserves:
- **Model**: The Claude model used (opus, sonnet, haiku)
- **Tools**: Enabled/disabled tools
- **Permission Mode**: How tool permissions are handled
- **Working Directory**: The directory where the session started
- **Settings**: Any custom settings applied

## Troubleshooting

### Can't Find a Session

```bash
# List all sessions with timestamps
ls -lt ~/.claude/sessions/
```

### Session Corrupted

If a session fails to load:

```bash
# Remove the corrupted session
rm ~/.claude/sessions/abc123.json

# Or start fresh
claude
```

### Session Too Large

Very long sessions may slow down. Fork to start fresh:

```bash
claude --continue --fork-session
> Let's continue with a fresh session
```

## Hands-On Exercise

Complete this session management workflow:

1. **Start a new session**:
   ```bash
   claude
   > Create a simple calculator module in Python
   ```

2. **Get the session ID**:
   ```
   > What's the session ID for this conversation?
   ```

3. **Exit**:
   ```
   /exit
   ```

4. **Continue the session**:
   ```bash
   claude --continue
   > Add support for square root
   /exit
   ```

5. **Fork the session**:
   ```bash
   claude --continue --fork-session
   > Instead of square root, add trigonometric functions
   /exit
   ```

6. **Browse sessions**:
   ```bash
   claude --resume
   # Select the original calculator session
   ```

7. **Check session files**:
   ```bash
   ls -lh ~/.claude/sessions/
   ```

## Summary

You've learned:
- ✅ How sessions preserve conversation history
- ✅ Using `--continue` to resume recent work
- ✅ Using `--resume` to access specific sessions
- ✅ Forking sessions with `--fork-session`
- ✅ Linking sessions to pull requests
- ✅ Managing session storage and cleanup
- ✅ Best practices for session management

## Next Steps

Continue to **[Module 05: Model Selection](./05-model-selection.md)** to learn how to choose and switch between Claude models.

## Additional Resources

- Sessions are stored in `~/.claude/sessions/`
- Use `--no-session-persistence` for one-off queries
- Session IDs are UUIDs

---

**Navigation**: [← Print Mode](./03-print-mode.md) | [Index](./00-index.md) | [Next: Model Selection →](./05-model-selection.md)
