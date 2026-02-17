# Module 02: Interactive Mode

## Learning Objectives

- Start and navigate interactive sessions
- Use Claude Code's interactive commands
- Understand file operations in interactive mode
- Work with multi-turn conversations
- Master session navigation

## Prerequisites

- Completed [Module 01: Installation](./01-installation.md)
- Authenticated Claude Code account

## Overview

Interactive mode is Claude Code's default mode, providing a conversational interface where you can:
- Have multi-turn conversations with Claude
- Work on complex tasks iteratively
- Allow Claude to read, write, and edit files
- Maintain context across multiple interactions

## Starting an Interactive Session

Launch Claude Code in interactive mode:

```bash
claude
```

You'll see a prompt like:

```
Claude Code v2.1.42
Type /help for commands or describe your task

>
```

### Starting with a Prompt

You can also start with an initial prompt:

```bash
claude "Help me create a Python script to process CSV files"
```

This begins an interactive session with your prompt as the first message.

## Interactive Commands

Claude Code provides built-in commands (called "skills") that start with `/`:

### Getting Help

```
/help
```

Displays all available commands and their descriptions.

### Session Management

```
/clear
```
Clears the current conversation (but doesn't delete the session).

```
/exit
```
or press `Ctrl+D` to exit the interactive session.

### Context Commands

```
/add <file>
```
Explicitly adds a file to the conversation context.

```
/files
```
Shows files Claude has accessed in this session.

### Settings Commands

```
/model
```
View or change the current model (sonnet, opus, haiku).

```
/settings
```
View current session settings.

## Working with Files

Claude can interact with your filesystem in interactive mode.

### Reading Files

Simply ask Claude to read files:

```
> Read the contents of package.json
```

Claude will use its Read tool to access the file.

### Writing Files

Ask Claude to create or modify files:

```
> Create a README.md file explaining this project
```

### Editing Files

Claude can make precise edits:

```
> In app.js, update the port from 3000 to 8080
```

### Permission Modes

By default, Claude asks for permission before file operations. You can adjust this with `--permission-mode`:

- `default`: Ask for each operation (default)
- `acceptEdits`: Auto-approve reads and edits, ask for new files and Bash commands
- `plan`: Claude creates a plan first, then executes after your approval
- `dontAsk`: Auto-deny tool uses unless explicitly pre-approved in settings
- `bypassPermissions`: Bypass all permission checks (dangerous, use only in sandboxed environments)

> **Important**: `dontAsk` does **not** auto-approve all operations. It auto-denies tools that aren't pre-approved, preventing Claude from prompting you. See [Module 06: Tools & Permissions](./06-tools-permissions.md) for details.

## Multi-Turn Conversations

Interactive mode excels at complex, iterative tasks.

### Example: Building a Web Scraper

```
> I need to build a Python web scraper for news articles

Claude: I'll help you build a Python web scraper...

> Make it async using aiohttp

Claude: I'll update the scraper to use async...

> Add error handling for network timeouts

Claude: I'll add robust error handling...

> Write tests for the scraper

Claude: I'll create comprehensive tests...
```

Each message builds on previous context, allowing natural, iterative development.

## Context Awareness

Claude maintains awareness of:
- Previous messages in the conversation
- Files it has read or modified
- The current working directory
- Project structure (once explored)

### Automatic Context

Claude automatically understands:

```
> Create a new function in utils.py

Claude: [reads utils.py to understand existing code structure]
```

### Manual Context Addition

For large projects, explicitly add context:

```
> I'm working on a React app. The main component is in src/App.tsx

> Add a new button component
```

## Working Directory

Interactive sessions are tied to your current directory:

```bash
cd ~/projects/my-app
claude
```

Claude operates within `~/projects/my-app` and its subdirectories.

### Changing Directories

To work in a different directory, exit and restart:

```
/exit
```

```bash
cd ~/projects/other-app
claude
```

## Session Persistence

Interactive sessions are automatically saved and can be resumed later (covered in [Module 04: Sessions](./04-sessions.md)).

## Best Practices

### 1. Be Specific

❌ **Vague**: "Fix the bug"
✅ **Specific**: "Fix the null pointer exception in processData() when input is empty"

### 2. Iterate Incrementally

Break complex tasks into steps:

```
> Create a basic Express server
> Add authentication middleware
> Add rate limiting
> Add error handling
```

### 3. Review Changes

Always review Claude's changes before committing:

```
> Show me what changes you made to auth.js
```

### 4. Use Context Efficiently

For large files, guide Claude to relevant sections:

```
> In database.js, look at the connect() function and add retry logic
```

## Hands-On Exercise

Complete this interactive workflow:

1. **Start an interactive session**:
   ```bash
   mkdir ~/claude-workshop
   cd ~/claude-workshop
   claude
   ```

2. **Create a project**:
   ```
   > Create a simple Node.js project with package.json, index.js, and README.md
   ```

3. **Review files**:
   ```
   > Show me what files you created
   ```

4. **Make changes**:
   ```
   > Update index.js to include a function that calculates factorial
   ```

5. **Add tests**:
   ```
   > Create a test file for the factorial function
   ```

6. **Check context**:
   ```
   /files
   ```

7. **Exit cleanly**:
   ```
   /exit
   ```

## Summary

You've learned:
- ✅ How to start interactive sessions
- ✅ Built-in commands (skills) like `/help`, `/clear`, `/exit`
- ✅ File operations (read, write, edit)
- ✅ Multi-turn conversations for complex tasks
- ✅ Context management and session awareness
- ✅ Best practices for effective collaboration

## Next Steps

Continue to **[Module 03: Print Mode](./03-print-mode.md)** to learn how to use Claude Code in scripts and pipelines.

## Additional Resources

- Use `/help` anytime for command reference
- Press `Tab` for autocompletion (in supported terminals)
- Use `Ctrl+C` to cancel Claude's current response

---

**Navigation**: [← Installation](./01-installation.md) | [Index](./00-index.md) | [Next: Print Mode →](./03-print-mode.md)
