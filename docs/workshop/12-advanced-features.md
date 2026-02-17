# Module 12: Advanced Features

## Learning Objectives

- Master context management with `--file` and `--add-dir`
- Use structured output with `--json-schema`
- Debug Claude Code effectively
- Optimize performance and costs
- Integrate Claude Code into complex workflows
- Handle authentication and API management
- Use beta features
- Build production-ready AI workflows

## Prerequisites

- Completed [Module 11: Hooks](./11-hooks.md)
- All previous modules
- Solid understanding of Claude Code fundamentals

## Advanced Context Management

### Adding Files Explicitly

Add specific files to context at startup:

```bash
claude --file README.md --file docs/architecture.md
> Explain the project architecture
```

### Adding Entire Directories

Include directories in Claude's accessible scope:

```bash
claude --add-dir src/ --add-dir tests/
> Analyze the codebase and test coverage
```

### Multiple Directories

```bash
claude --add-dir src/ --add-dir lib/ --add-dir tests/
```

### Remote Files

Add files from API responses (advanced):

```bash
# File resources from Claude API
claude --file file_abc123:document.pdf --file file_def456:image.png
```

## Structured Output with JSON Schema

Force Claude to return data in a specific format:

### Example: User Object

```bash
claude -p "Generate a user" --json-schema '{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "email": {"type": "string", "format": "email"},
    "age": {"type": "integer", "minimum": 0}
  },
  "required": ["name", "email", "age"]
}'
```

Output:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30
}
```

### Example: API Response

```bash
claude -p "Generate API endpoint metadata" --json-schema '{
  "type": "object",
  "properties": {
    "endpoint": {"type": "string"},
    "method": {"type": "string", "enum": ["GET", "POST", "PUT", "DELETE"]},
    "parameters": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {"type": "string"},
          "type": {"type": "string"},
          "required": {"type": "boolean"}
        }
      }
    }
  },
  "required": ["endpoint", "method", "parameters"]
}'
```

### Example: Structured Data Extraction

```bash
# Extract structured data from text
cat resume.txt | claude -p "Extract candidate information" --json-schema '{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "skills": {"type": "array", "items": {"type": "string"}},
    "experience_years": {"type": "integer"},
    "education": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "degree": {"type": "string"},
          "institution": {"type": "string"},
          "year": {"type": "integer"}
        }
      }
    }
  }
}'
```

## Debugging Claude Code

### Basic Debug Mode

Enable debug output:

```bash
claude --debug
```

Shows detailed execution information.

### Filtered Debug Mode

Debug specific categories:

```bash
# Debug only API calls
claude --debug api

# Debug multiple categories
claude --debug api,tools

# Debug everything except specific categories
claude --debug '!mcp,!file'
```

### Debug Categories

- `api`: API requests and responses
- `tools`: Tool execution
- `mcp`: MCP server communication
- `hooks`: Hook execution
- `file`: File operations
- `1p`: First-party integrations

### Debug to File

Write debug logs to a file:

```bash
claude --debug-file debug.log
> Perform complex operation

# View the log
cat debug.log
```

## Budget Management

### Set Maximum Budget

Limit spending on API calls (print mode only):

```bash
claude -p "Complex analysis task" --max-budget-usd 5.00
```

Claude stops if it would exceed $5.00.

### Budget for Long-Running Tasks

```bash
claude --max-budget-usd 10.00
> Analyze this entire codebase for optimization opportunities
```

### Budget + Fallback Model

```bash
claude -p "Task" \
  --model opus \
  --fallback-model sonnet \
  --max-budget-usd 2.00
```

Uses Opus but falls back to cheaper Sonnet if needed.

## Authentication & API Management

### Interactive Login

Authenticate via the REPL:

```bash
claude
> /login
```

This opens your browser for authentication and stores credentials securely.

### Using API Keys

For API key users or CI/CD environments:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
claude -p "Hello, Claude!"
```

Add to your shell profile for persistence:

```bash
echo 'export ANTHROPIC_API_KEY="sk-ant-..."' >> ~/.zshrc
source ~/.zshrc
```

## Beta Features

Enable experimental features:

```bash
claude --betas feature1,feature2
```

Example with prompt caching:

```bash
claude --betas prompt-caching
```

> **Note**: Beta feature identifiers may change between versions. Use `claude --help` to see currently available beta features.

> **Note**: Beta features available only to API key users

## Advanced Model Configuration

### Model by Full ID

Use specific model versions:

```bash
claude --model claude-opus-4-6
claude --model claude-sonnet-4-5-20250929
claude --model claude-haiku-4-5-20251001
```

### Model + Effort Combination

```bash
# High effort with Opus for maximum quality
claude --model opus --effort high
> Design a comprehensive system architecture

# Low effort with Haiku for speed
claude --model haiku --effort low
> Quick syntax check
```

## Advanced I/O Patterns

### Stream JSON Input

For real-time streaming applications:

```bash
echo '{"prompt":"Hello"}' | \
  claude -p \
    --input-format stream-json \
    --output-format stream-json
```

### Replay User Messages

Echo user messages for acknowledgment:

```bash
claude -p \
  --input-format stream-json \
  --output-format stream-json \
  --replay-user-messages
```

Useful for chat applications.

### Include Partial Messages

Get responses as they arrive:

```bash
claude -p "Count to 100" \
  --output-format stream-json \
  --include-partial-messages
```

## Chrome Integration

Enable Claude in Chrome:

```bash
claude --chrome
```

Disable:

```bash
claude --no-chrome
```

## IDE Integration

Auto-connect to IDE:

```bash
claude --ide
```

Connects to VS Code, Cursor, or other supported IDEs if exactly one is available.

## Advanced Settings Management

### Multiple Setting Sources

Load settings from specific sources:

```bash
# Only user settings
claude --setting-sources user

# User and project settings
claude --setting-sources user,project

# All settings (default)
claude --setting-sources user,project,local
```

### Custom Settings File

Load additional settings:

```bash
claude --settings ./custom-settings.json
```

Or inline JSON:

```bash
claude --settings '{"model":"opus","permissionMode":"plan"}'
```

## System Prompt Customization

### Set System Prompt

```bash
claude --system-prompt "You are a security expert reviewing code for vulnerabilities"
```

### Append to System Prompt

```bash
claude --append-system-prompt "Always explain your reasoning step by step"
```

## Performance Optimization

### 1. Use Appropriate Models

```bash
# Quick tasks → Haiku
claude --model haiku -p "Fix typo in README"

# Balanced tasks → Sonnet (default)
claude --model sonnet

# Complex tasks → Opus
claude --model opus
```

### 2. Minimize Context

Only add necessary files:

```bash
# ❌ Too broad
claude --add-dir .

# ✅ Focused
claude --add-dir src/auth --add-dir tests/auth
```

### 3. Use Print Mode for Scripts

```bash
# Print mode is faster for automation
claude -p "Generate config" > config.json
```

### 4. Leverage Session Resumption

```bash
# Reuse context from previous session
claude --continue
```

### 5. Disable Unnecessary Features

```bash
# Skip session persistence for ephemeral tasks
claude -p "Quick query" --no-session-persistence

# Disable slash commands if not needed
claude --disable-slash-commands
```

## Production Workflow Patterns

### Pattern 1: CI/CD Integration

`.github/workflows/claude-review.yml`:

```yaml
name: AI Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install Claude Code
        run: npm install -g claude-code

      - name: Setup Authentication
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: echo "API key configured"

      - name: Review PR
        run: |
          git diff origin/main... > changes.diff
          claude -p "Review this PR for issues" < changes.diff > review.md

      - name: Post Review
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('review.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            });
```

### Pattern 2: Git Hook Integration

`.git/hooks/pre-commit`:

```bash
#!/bin/bash
# Use Claude to review commits before they're made

STAGED_FILES=$(git diff --cached --name-only --diff-filter=ACMR)

if [ -z "$STAGED_FILES" ]; then
  exit 0
fi

echo "🤖 Running AI code review..."

REVIEW=$(git diff --cached | claude -p "Quick code review. Flag only critical issues." --model haiku)

if echo "$REVIEW" | grep -i "critical\|error\|security"; then
  echo "⚠️ AI reviewer found issues:"
  echo "$REVIEW"
  echo ""
  echo "Commit anyway? (y/n)"
  read -r response
  if [ "$response" != "y" ]; then
    exit 1
  fi
fi

exit 0
```

### Pattern 3: Automated Documentation

```bash
#!/bin/bash
# Update documentation when code changes

for file in src/**/*.js; do
  DOC_FILE="docs/$(basename $file .js).md"

  claude -p "Generate documentation for $file" \
    --model sonnet \
    --json-schema '{
      "type": "object",
      "properties": {
        "summary": {"type": "string"},
        "functions": {"type": "array"},
        "examples": {"type": "array"}
      }
    }' > "$DOC_FILE"
done
```

### Pattern 4: Intelligent Test Generation

```bash
#!/bin/bash
# Generate tests for modified files

CHANGED_FILES=$(git diff --name-only main...HEAD | grep '\.js$' | grep -v '\.test\.js$')

for file in $CHANGED_FILES; do
  TEST_FILE="${file%.js}.test.js"

  if [ ! -f "$TEST_FILE" ]; then
    echo "Generating tests for $file..."
    claude -p "Generate comprehensive Jest tests for $file" \
      --model sonnet \
      --agent test-generator > "$TEST_FILE"
  fi
done
```

## Troubleshooting Advanced Issues

### High Memory Usage

```bash
# Fork large sessions to start fresh
claude --continue --fork-session

# Or disable session persistence
claude -p --no-session-persistence
```

### Slow Performance

```bash
# Use Haiku for faster responses
claude --model haiku

# Reduce context
claude --add-dir src/specific-module
# instead of
# claude --add-dir .
```

### API Rate Limits

```bash
# Add delays between requests
sleep 2
claude -p "Task 1"

sleep 2
claude -p "Task 2"
```

### Authentication Errors

```bash
# Re-authenticate via the REPL
claude
> /login

# Or set your API key
export ANTHROPIC_API_KEY="sk-ant-your-key-here"
```

## Hands-On Exercise

Complete these advanced tasks:

1. **Structured output**:
   ```bash
   claude -p "Generate 3 users" --json-schema '{
     "type": "array",
     "items": {
       "type": "object",
       "properties": {
         "name": {"type": "string"},
         "age": {"type": "integer"}
       }
     }
   }' | jq '.'
   ```

2. **Context management**:
   ```bash
   mkdir -p test-context/{src,tests,docs}
   echo "# Project" > test-context/README.md
   echo "function add(a,b){return a+b}" > test-context/src/math.js

   cd test-context
   claude --add-dir src --add-dir docs
   > Explain the project structure
   /exit
   ```

3. **Debug mode**:
   ```bash
   claude --debug api --debug-file debug.log
   > Read package.json
   /exit
   cat debug.log
   ```

4. **Budget control**:
   ```bash
   claude -p "Count to 10" --max-budget-usd 0.01 --model haiku
   ```

5. **Production workflow**:
   ```bash
   # Create a simple CI script
   cat > review-pr.sh << 'EOF'
   #!/bin/bash
   git diff main > changes.diff
   claude -p "Review for bugs and issues" \
     --model sonnet \
     --max-budget-usd 1.00 \
     < changes.diff
   EOF
   chmod +x review-pr.sh
   ```

## Summary

You've mastered:
- ✅ Advanced context management (`--file`, `--add-dir`)
- ✅ Structured output with JSON schemas
- ✅ Debugging with `--debug` and `--debug-file`
- ✅ Budget management with `--max-budget-usd`
- ✅ Authentication and API configuration
- ✅ Beta features and advanced model options
- ✅ Performance optimization strategies
- ✅ Production workflow patterns
- ✅ CI/CD integration
- ✅ Troubleshooting advanced issues

## Conclusion

Congratulations! You've completed the Claude Code workshop. You now have the skills to:

- Use Claude Code effectively in any workflow
- Build custom agents, skills, and plugins
- Integrate Claude into production systems
- Optimize performance and costs
- Debug and troubleshoot issues
- Create advanced automation pipelines

## Next Steps

### Continue Learning

- Build your own custom agents for your projects
- Create team-wide skills and plugins
- Integrate Claude Code into your CI/CD pipeline
- Experiment with MCP servers
- Share your learnings with the community

### Join the Community

- [Claude Code GitHub](https://github.com/anthropics/claude-code)
- [Claude Community Forum](https://community.anthropic.com)
- [Report Issues](https://github.com/anthropics/claude-code/issues)

### Stay Updated

```bash
# Keep Claude Code updated
npm update -g claude-code
```

## Additional Resources

- [Official Documentation](https://docs.anthropic.com/claude-code)
- [API Reference](https://docs.anthropic.com/api)
- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [APS Standard](https://github.com/chris-buckley/agnostic-prompt-standard)
- [Example Workflows](https://github.com/anthropics/claude-code/tree/main/examples)

## Feedback

Help improve this workshop:
- Report issues or suggestions
- Contribute examples and use cases
- Share your success stories

Thank you for completing the Claude Code workshop!

---

**Navigation**: [← Hooks](./11-hooks.md) | [Index](./00-index.md)
