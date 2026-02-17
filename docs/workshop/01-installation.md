# Module 01: Installation

## Learning Objectives

- Install Claude Code using npm
- Authenticate with your Claude account
- Verify your installation
- Understand system requirements

## Prerequisites

- Node.js 18 or higher
- npm or another package manager (yarn, pnpm)
- A Claude account (sign up at https://claude.ai)

## System Requirements

Claude Code works on:
- **macOS**: 10.15 (Catalina) or later
- **Linux**: Most modern distributions
- **Windows**: Windows 10 or later (via WSL recommended)

### Minimum Specs
- 4 GB RAM
- 500 MB disk space
- Internet connection

## Installation Steps

### 1. Install via npm

The easiest way to install Claude Code is through npm:

```bash
npm install -g claude-code
```

This installs Claude Code globally, making the `claude` command available system-wide.

> **Alternative**: Use `npx claude` to run without installing globally

### 2. Verify Installation

Check that Claude Code is installed correctly:

```bash
claude --version
```

You should see output like:

```
Claude Code v2.1.42
```

### 3. Check Available Commands

View all available commands and options:

```bash
claude --help
```

This displays comprehensive help information about Claude Code's capabilities.

## Authentication

Claude Code requires authentication to access Claude's AI capabilities.

### Option 1: Interactive Login via REPL (Recommended)

Launch Claude Code and use the `/login` command:

```bash
claude
```

Then in the interactive session:

```
> /login
```

This will open your browser to authenticate with your Claude account and store credentials securely.

### Option 2: API Key

For API key users or CI/CD environments, set the `ANTHROPIC_API_KEY` environment variable:

```bash
export ANTHROPIC_API_KEY="sk-ant-your-api-key-here"
```

Add it to your shell profile (`~/.bashrc`, `~/.zshrc`) for persistence:

```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-your-api-key-here"' >> ~/.zshrc
source ~/.zshrc
```

### Verify Authentication

Test that you're authenticated:

```bash
claude -p "Hello, Claude! What's 2+2?"
```

You should see Claude respond with the answer.

## Updating Claude Code

Keep Claude Code up to date to access new features:

```bash
npm update -g claude-code
```

### Version Management

View your current version:

```bash
claude --version
```

View available versions:

```bash
npm view claude-code versions
```

## Troubleshooting

### Command Not Found

If `claude` isn't recognized after installation:

1. **Check npm global bin path**:
   ```bash
   npm config get prefix
   ```

2. **Add to PATH** (if needed):
   ```bash
   export PATH="$(npm config get prefix)/bin:$PATH"
   ```

3. **Restart your terminal**

### Authentication Issues

If authentication fails:

1. **Check your internet connection**
2. **Verify your Claude account** is active at https://claude.ai
3. **Try re-authenticating** by launching Claude Code and running `/login`:
   ```bash
   claude
   > /login
   ```
4. **For API key users**, verify your key is set:
   ```bash
   echo $ANTHROPIC_API_KEY
   ```

### Permission Errors

If you see permission errors on Linux/macOS:

```bash
sudo npm install -g claude-code
```

Or configure npm to install without sudo:

```bash
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

## Configuration Files

Claude Code stores configuration in:

- **macOS/Linux**: `~/.claude/`
- **Windows**: `%USERPROFILE%\.claude\`

Key files:
- `config.json` - User settings
- `auth.json` - Authentication tokens
- `sessions/` - Conversation history

## Hands-On Exercise

Complete these steps to verify your installation:

1. **Install Claude Code**:
   ```bash
   npm install -g claude-code
   ```

2. **Verify installation**:
   ```bash
   claude --version
   claude --help
   ```

3. **Authenticate** (choose one):
   ```bash
   # Option A: Interactive login
   claude
   > /login
   > /exit

   # Option B: API key
   export ANTHROPIC_API_KEY="sk-ant-your-api-key-here"
   ```

4. **Run your first command**:
   ```bash
   claude -p "Explain what Claude Code is in one sentence"
   ```

5. **Check your config directory**:
   ```bash
   ls -la ~/.claude/
   ```

## Summary

You've successfully:
- ✅ Installed Claude Code via npm
- ✅ Verified the installation
- ✅ Authenticated with your Claude account
- ✅ Ran your first Claude command
- ✅ Located configuration files

## Next Steps

Now that Claude Code is installed, continue to **[Module 02: Interactive Mode](./02-interactive-mode.md)** to learn how to have conversations with Claude.

## Additional Resources

- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Claude API Documentation](https://docs.anthropic.com)
- [npm Package](https://www.npmjs.com/package/claude-code)

---

**Navigation**: [← Index](./00-index.md) | [Next: Interactive Mode →](./02-interactive-mode.md)
