# Module 09: Plugins

## Learning Objectives

- Understand Claude Code's plugin system
- Install and use plugins
- Configure plugin directories
- Explore plugin capabilities
- Develop custom plugins
- Manage plugin lifecycles

> **Note**: The plugin system in Claude Code is evolving. Some features described in this module may be experimental or subject to change. Always refer to the official documentation for the most current plugin API.

## Prerequisites

- Completed [Module 08: Skills](./08-skills.md)
- Basic Node.js/TypeScript knowledge
- Understanding of CLI tools

## What are Plugins?

**Plugins** extend Claude Code's capabilities beyond built-in features. They can:

- Add new commands and subcommands
- Integrate with external services
- Modify Claude's behavior
- Provide custom tools and utilities
- Enhance the user interface
- Add automation capabilities

### Plugins vs Skills vs MCP

| Feature | Skills | MCP Servers | Plugins |
|---------|--------|-------------|---------|
| **Purpose** | Reusable prompts | External tools/data | Extend CLI itself |
| **Format** | Markdown (APS) | Separate process | JavaScript/TypeScript |
| **Scope** | AI workflows | Tool integration | CLI functionality |
| **Examples** | `/commit`, `/review` | Web search, DB access | Custom commands |

## Plugin Directory Structure

Plugins are loaded from:

1. **Global plugins**: `~/.claude/plugins/`
2. **Project plugins**: `./.claude/plugins/` (current directory)
3. **Custom directories**: Via `--plugin-dir`

### Plugin File Structure

```
my-plugin/
├── package.json
├── index.js (or index.ts)
└── README.md
```

Minimal `package.json`:

```json
{
  "name": "my-claude-plugin",
  "version": "1.0.0",
  "main": "index.js",
  "claudePlugin": {
    "apiVersion": "0.1.0"
  }
}
```

## Installing Plugins

### From npm

```bash
npm install -g claude-plugin-example
```

Claude automatically discovers globally installed plugins with `claude-plugin-` prefix.

### From Local Directory

```bash
mkdir -p ~/.claude/plugins/
cd ~/.claude/plugins/
git clone https://github.com/user/my-plugin.git
```

### From Project

```bash
mkdir -p .claude/plugins/
cp -r ~/Downloads/my-plugin .claude/plugins/
```

## Using Plugins

### Loading Plugins

Plugins are loaded automatically from standard directories:

```bash
claude
# Plugins from ~/.claude/plugins/ are loaded
```

### Loading from Custom Directory

```bash
claude --plugin-dir ~/my-plugins
```

Multiple directories:

```bash
claude --plugin-dir ~/my-plugins --plugin-dir ~/team-plugins
```

### Temporary Plugin Usage

Load plugins for a single session:

```bash
claude --plugin-dir ./temp-plugins
```

## Plugin Commands

Use the `plugin` command to manage plugins:

### List Installed Plugins

```bash
claude plugin list
```

Output:
```
Installed plugins:
- git-helper (v1.2.0): Enhanced git integration
- ai-commit (v2.0.1): AI-powered commit messages
- deploy-tools (v0.5.0): Deployment utilities
```

### Plugin Information

```bash
claude plugin info git-helper
```

Shows detailed information about the plugin.

### Enable/Disable Plugins

```bash
# Disable a plugin
claude plugin disable git-helper

# Re-enable
claude plugin enable git-helper
```

## Creating a Simple Plugin

### Example: Custom Greeting Plugin

Create `~/.claude/plugins/hello-plugin/package.json`:

```json
{
  "name": "claude-plugin-hello",
  "version": "1.0.0",
  "main": "index.js",
  "claudePlugin": {
    "apiVersion": "0.1.0",
    "description": "Adds a hello command"
  }
}
```

Create `~/.claude/plugins/hello-plugin/index.js`:

```javascript
export default function(api) {
  // Register a new command
  api.commands.register({
    name: 'hello',
    description: 'Greet the user',
    options: [
      {
        name: 'name',
        description: 'Name to greet',
        required: false
      }
    ],
    async action(options) {
      const name = options.name || 'World';
      console.log(`Hello, ${name}!`);
      console.log(`Current time: ${new Date().toLocaleString()}`);
    }
  });

  return {
    name: 'hello-plugin',
    version: '1.0.0'
  };
}
```

### Using Your Plugin

```bash
claude hello
# Output: Hello, World!
#         Current time: 2/17/2026, 10:30:00 AM

claude hello --name Alice
# Output: Hello, Alice!
#         Current time: 2/17/2026, 10:30:00 AM
```

## Plugin API

> **Experimental**: The plugin API described below is based on early documentation and may not match the current Claude Code v2.1.42 implementation. Check the [official documentation](https://docs.anthropic.com/claude-code) for the latest plugin API reference.

### Available APIs

Plugins have access to:

#### 1. Commands API

```javascript
api.commands.register({
  name: 'my-command',
  description: 'My custom command',
  options: [...],
  action: async (options) => { ... }
});
```

#### 2. Configuration API

```javascript
// Read configuration
const config = await api.config.get('myPlugin');

// Write configuration
await api.config.set('myPlugin', { setting: 'value' });
```

#### 3. Events API

```javascript
// Listen to events
api.events.on('session:start', (session) => {
  console.log('Session started:', session.id);
});

api.events.on('tool:executed', (tool, result) => {
  console.log(`Tool ${tool} executed`);
});
```

#### 4. Logger API

```javascript
api.logger.info('Information message');
api.logger.warn('Warning message');
api.logger.error('Error message');
api.logger.debug('Debug message');
```

#### 5. Claude API

```javascript
// Invoke Claude programmatically
const response = await api.claude.query('What is 2+2?', {
  model: 'sonnet'
});
```

## Advanced Plugin Example

### Git Integration Plugin

```javascript
// ~/.claude/plugins/git-tools/index.js
export default function(api) {
  api.commands.register({
    name: 'git-summary',
    description: 'AI summary of recent git activity',
    async action() {
      const { execSync } = await import('child_process');

      // Get git log
      const log = execSync('git log -10 --oneline').toString();

      // Get current status
      const status = execSync('git status --short').toString();

      // Ask Claude to summarize
      const summary = await api.claude.query(
        `Summarize this git activity:\n\nRecent commits:\n${log}\n\nCurrent status:\n${status}`,
        { model: 'haiku' }
      );

      console.log(summary);
    }
  });

  api.events.on('session:start', (session) => {
    // Check if we're in a git repository
    try {
      const { execSync } = require('child_process');
      const branch = execSync('git branch --show-current').toString().trim();
      api.logger.info(`Git branch: ${branch}`);
    } catch {
      // Not a git repo
    }
  });

  return {
    name: 'git-tools',
    version: '1.0.0'
  };
}
```

### Deployment Validation Plugin

```javascript
// ~/.claude/plugins/deploy-validator/index.js
export default function(api) {
  api.commands.register({
    name: 'pre-deploy',
    description: 'Run pre-deployment checks',
    options: [
      {
        name: 'environment',
        description: 'Target environment (staging/production)',
        required: true
      }
    ],
    async action(options) {
      const { execSync } = await import('child_process');
      const checks = [];

      // Run tests
      try {
        execSync('npm test');
        checks.push('✅ Tests passed');
      } catch {
        checks.push('❌ Tests failed');
      }

      // Check for uncommitted changes
      try {
        const status = execSync('git status --porcelain').toString();
        if (status.trim()) {
          checks.push('❌ Uncommitted changes detected');
        } else {
          checks.push('✅ No uncommitted changes');
        }
      } catch {}

      // Security audit
      try {
        execSync('npm audit --audit-level=high');
        checks.push('✅ No high-severity vulnerabilities');
      } catch {
        checks.push('⚠️  Security vulnerabilities found');
      }

      console.log('\n📋 Pre-deployment Checks:');
      checks.forEach(check => console.log(`  ${check}`));

      // Ask Claude for recommendations
      const report = checks.join('\n');
      const advice = await api.claude.query(
        `Based on these pre-deployment checks, should we proceed with deployment to ${options.environment}?\n\n${report}`,
        { model: 'sonnet' }
      );

      console.log('\n🤖 Claude\'s recommendation:');
      console.log(advice);
    }
  });

  return {
    name: 'deploy-validator',
    version: '1.0.0'
  };
}
```

## Plugin Best Practices

### 1. Namespace Commands

Prefix commands with your plugin name:

```javascript
api.commands.register({
  name: 'myplugin:action',
  description: 'My plugin action'
});
```

### 2. Handle Errors Gracefully

```javascript
async action(options) {
  try {
    // Plugin logic
  } catch (error) {
    api.logger.error('Plugin error:', error);
    console.error('Something went wrong. Please try again.');
  }
}
```

### 3. Provide Clear Documentation

Include a comprehensive README.md:

```markdown
# My Claude Plugin

## Installation
npm install -g claude-plugin-myplugin

## Usage
claude myplugin:command [options]

## Options
- --flag: Description of flag
```

### 4. Use Async/Await

```javascript
async action(options) {
  const result = await api.claude.query('...');
  return result;
}
```

### 5. Respect User Configuration

```javascript
const userPrefs = await api.config.get('myplugin') || {};
const model = userPrefs.model || 'sonnet';
```

## Publishing Plugins

### To npm

```bash
# In your plugin directory
npm publish
```

Users install with:

```bash
npm install -g claude-plugin-yourplugin
```

### To GitHub

```bash
git init
git add .
git commit -m "Initial plugin release"
git remote add origin https://github.com/user/claude-plugin-name.git
git push -u origin main
```

Users install with:

```bash
cd ~/.claude/plugins/
git clone https://github.com/user/claude-plugin-name.git
```

## Troubleshooting Plugins

### Plugin Not Loading

```bash
# Check plugin directories
ls -la ~/.claude/plugins/

# Verify package.json
cat ~/.claude/plugins/my-plugin/package.json
```

### Plugin Errors

Enable debug mode:

```bash
claude --debug plugin
```

### List Loaded Plugins

```bash
claude plugin list
```

## Hands-On Exercise

Complete these plugin tasks:

1. **Create a simple plugin**:
   ```bash
   mkdir -p ~/.claude/plugins/time-plugin

   cat > ~/.claude/plugins/time-plugin/package.json << 'EOF'
   {
     "name": "claude-plugin-time",
     "version": "1.0.0",
     "main": "index.js",
     "claudePlugin": {
       "apiVersion": "0.1.0"
     }
   }
   EOF

   cat > ~/.claude/plugins/time-plugin/index.js << 'EOF'
   export default function(api) {
     api.commands.register({
       name: 'time',
       description: 'Show current time',
       async action() {
         console.log(`Current time: ${new Date().toLocaleString()}`);
         console.log(`Unix timestamp: ${Date.now()}`);
       }
     });
     return { name: 'time-plugin', version: '1.0.0' };
   }
   EOF
   ```

2. **List plugins**:
   ```bash
   claude plugin list
   ```

3. **Use your plugin**:
   ```bash
   claude time
   ```

4. **Create a git info plugin**:
   ```bash
   mkdir -p ~/.claude/plugins/git-info

   cat > ~/.claude/plugins/git-info/package.json << 'EOF'
   {
     "name": "claude-plugin-git-info",
     "version": "1.0.0",
     "main": "index.js",
     "claudePlugin": {
       "apiVersion": "0.1.0"
     }
   }
   EOF

   cat > ~/.claude/plugins/git-info/index.js << 'EOF'
   import { execSync } from 'child_process';

   export default function(api) {
     api.commands.register({
       name: 'git:info',
       description: 'Show git repository information',
       async action() {
         try {
           const branch = execSync('git branch --show-current').toString().trim();
           const commits = execSync('git log --oneline -5').toString();

           console.log(`\n📁 Current branch: ${branch}\n`);
           console.log('📝 Recent commits:');
           console.log(commits);
         } catch (error) {
           console.error('Not a git repository');
         }
       }
     });
     return { name: 'git-info', version: '1.0.0' };
   }
   EOF
   ```

5. **Test your git plugin**:
   ```bash
   cd ~/your-git-repo
   claude git:info
   ```

## Summary

You've learned:
- ✅ What plugins are and how they differ from skills/MCP
- ✅ Installing plugins from npm and local directories
- ✅ Loading plugins with `--plugin-dir`
- ✅ Managing plugins with `claude plugin` commands
- ✅ Creating custom plugins with the plugin API
- ✅ Advanced plugin features (events, configuration, Claude API)
- ✅ Publishing and sharing plugins
- ✅ Plugin best practices

## Next Steps

Continue to **[Module 10: Custom Agents](./10-custom-agents.md)** to learn how to build specialized agents.

## Additional Resources

- Plugin directory: `~/.claude/plugins/`
- `claude plugin --help` for plugin commands
- Example plugins: `~/.claude/plugins/examples/`

---

**Navigation**: [← Skills](./08-skills.md) | [Index](./00-index.md) | [Next: Custom Agents →](./10-custom-agents.md)
