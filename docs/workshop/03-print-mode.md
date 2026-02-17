# Module 03: Print Mode

## Learning Objectives

- Use Claude Code in print mode for one-shot commands
- Integrate Claude into scripts and pipelines
- Control output formats (text, JSON, stream-JSON)
- Use Claude with stdin/stdout effectively
- Understand when to use print vs interactive mode

## Prerequisites

- Completed [Module 02: Interactive Mode](./02-interactive-mode.md)
- Basic understanding of shell pipelines

## Overview

Print mode (`-p` or `--print`) is Claude Code's non-interactive mode. It:
- Executes a single prompt and exits
- Returns results to stdout
- Works in pipes and scripts
- Supports multiple output formats
- Doesn't maintain session history (by default)

## Basic Usage

### Simple Print Command

```bash
claude -p "What is the capital of France?"
```

Output:
```
The capital of France is Paris.
```

### With Shell Variables

```bash
LANGUAGE="Python"
claude -p "Write a hello world program in $LANGUAGE"
```

## Output Formats

### Text Format (Default)

Plain text output, suitable for human reading:

```bash
claude -p "Explain async/await in one sentence" --output-format text
```

### JSON Format

Structured output for parsing:

```bash
claude -p "List 5 programming languages" --output-format json
```

Returns:
```json
{
  "content": [
    {
      "type": "text",
      "text": "1. Python\n2. JavaScript\n..."
    }
  ],
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 15,
    "output_tokens": 42
  }
}
```

### Stream JSON Format

Real-time streaming responses:

```bash
claude -p "Count to 10" --output-format stream-json
```

Each chunk arrives as a separate JSON event.

## Using with Pipes

### Piping Input

```bash
cat error.log | claude -p "Analyze this error log and suggest fixes"
```

### Piping Output

```bash
claude -p "Generate 10 random user names" | head -5
```

### Chaining Commands

```bash
git diff | claude -p "Write a commit message for these changes" | git commit -F -
```

## Practical Examples

### Code Review

```bash
git diff main | claude -p "Review this code and suggest improvements"
```

### Documentation Generation

```bash
claude -p "Read src/api.js and generate API documentation" > docs/API.md
```

### Data Transformation

```bash
cat users.csv | claude -p "Convert this CSV to JSON" > users.json
```

### Error Analysis

```bash
npm test 2>&1 | claude -p "Analyze these test failures and suggest fixes"
```

### Commit Messages

```bash
git diff --staged | claude -p "Write a concise commit message"
```

## Working with Files

### Reading Files

```bash
claude -p "Summarize README.md"
```

Claude automatically accesses files in the current directory.

### Multiple Files

```bash
claude -p "Compare app.js and app.test.js and suggest improvements"
```

### Adding Directories

```bash
claude -p "Analyze the code quality of this project" --add-dir src/
```

## Scripting with Claude

### Bash Script Example

```bash
#!/bin/bash
# analyze-pr.sh

# Get PR diff
git diff main > /tmp/diff.txt

# Analyze with Claude
ANALYSIS=$(claude -p "Review this code diff and list potential issues" < /tmp/diff.txt)

# Post as comment
echo "$ANALYSIS" | gh pr comment --body-file -

echo "Analysis posted to PR"
```

### Python Script Example

```python
#!/usr/bin/env python3
import subprocess
import json

def ask_claude(prompt):
    result = subprocess.run(
        ['claude', '-p', prompt, '--output-format', 'json'],
        capture_output=True,
        text=True
    )
    return json.loads(result.stdout)

response = ask_claude("List 3 Python best practices")
print(response['content'][0]['text'])
```

## Advanced Options

### Input Format

For complex inputs, use stream-JSON format:

```bash
echo '{"prompt": "Hello"}' | claude -p --input-format stream-json
```

### Budget Control

Limit spending on API calls:

```bash
claude -p "Analyze this codebase" --max-budget-usd 0.50
```

### Model Selection

Choose a specific model for print mode:

```bash
claude -p "Quick question: what's 2+2?" --model haiku
```

### Fallback Models

Auto-fallback if the primary model is overloaded:

```bash
claude -p "Complex analysis..." --model opus --fallback-model sonnet
```

## Session Management in Print Mode

### Disable Session Persistence

For ephemeral operations:

```bash
claude -p "One-time question" --no-session-persistence
```

### Resume in Print Mode

Continue a previous conversation:

```bash
claude -p "Follow up on our previous discussion" --resume abc123
```

## Structured Output

Use JSON schema to guarantee output format:

```bash
claude -p "Generate a user object" --json-schema '{
  "type": "object",
  "properties": {
    "name": {"type": "string"},
    "age": {"type": "number"}
  },
  "required": ["name", "age"]
}'
```

## When to Use Print Mode

### ✅ Use Print Mode For:

- **One-shot queries**: Single question, single answer
- **Scripts and automation**: CI/CD, git hooks, automated tasks
- **Pipelines**: Processing data streams
- **Programmatic access**: Calling from other languages
- **Batch processing**: Iterating over multiple inputs

### ❌ Use Interactive Mode For:

- **Iterative development**: Building features step-by-step
- **Complex tasks**: Multi-step workflows requiring back-and-forth
- **File operations**: When Claude needs to read/write multiple files
- **Debugging**: When you need to clarify requirements

## Best Practices

### 1. Be Self-Contained

Include all context in the prompt:

```bash
claude -p "In JavaScript, how do I parse JSON? Include error handling."
```

### 2. Use Appropriate Models

- `haiku`: Quick, cheap queries
- `sonnet`: Balanced performance
- `opus`: Complex reasoning

```bash
claude -p "Quick syntax check" --model haiku
```

### 3. Handle Errors

```bash
if ! claude -p "Validate config.json"; then
  echo "Validation failed"
  exit 1
fi
```

### 4. Quote Prompts

Always quote prompts to handle spaces and special characters:

```bash
claude -p "What's the difference between 'let' and 'const'?"
```

## Hands-On Exercise

Complete these print mode tasks:

1. **Simple query**:
   ```bash
   claude -p "Explain git rebase in one sentence"
   ```

2. **File analysis**:
   ```bash
   echo "console.log('hello')" > test.js
   claude -p "Review test.js for code quality"
   ```

3. **Piped input**:
   ```bash
   ls -la | claude -p "Explain what these files are"
   ```

4. **JSON output**:
   ```bash
   claude -p "List 3 colors" --output-format json | jq '.content[0].text'
   ```

5. **Create a script**:
   ```bash
   cat > analyze.sh << 'EOF'
   #!/bin/bash
   git log -1 --pretty=format:"%s" | \
     claude -p "Rate this commit message quality from 1-10 and explain"
   EOF
   chmod +x analyze.sh
   ./analyze.sh
   ```

## Summary

You've learned:
- ✅ How to use print mode with `-p/--print`
- ✅ Different output formats (text, json, stream-json)
- ✅ Piping input and output
- ✅ Scripting with Claude Code
- ✅ When to use print vs interactive mode
- ✅ Best practices for automation

## Next Steps

Continue to **[Module 04: Sessions](./04-sessions.md)** to learn how to manage and resume conversations.

## Additional Resources

- `claude --help` for all print mode options
- `man claude` for detailed documentation (if installed)
- [Claude API docs](https://docs.anthropic.com) for output formats

---

**Navigation**: [← Interactive Mode](./02-interactive-mode.md) | [Index](./00-index.md) | [Next: Sessions →](./04-sessions.md)
