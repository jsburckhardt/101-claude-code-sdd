# Module 05: Model Selection

## Learning Objectives

- Understand the Claude model family (Opus, Sonnet, Haiku)
- Choose the right model for different tasks
- Switch models during sessions
- Configure model settings
- Understand effort levels
- Use fallback models for reliability

## Prerequisites

- Completed [Module 04: Sessions](./04-sessions.md)
- Basic understanding of AI model capabilities

## The Claude Model Family

Claude Code supports three model tiers, each optimized for different use cases:

### Sonnet 4.5 (Default)
- **Balance**: Best performance-to-cost ratio
- **Use for**: Most development tasks
- **Strengths**: Code generation, analysis, general tasks
- **Cost**: Moderate
- **Model ID**: `claude-sonnet-4-5-20250929`

### Opus 4.6 (Most Capable)
- **Power**: Highest reasoning capability
- **Use for**: Complex architecture, critical decisions
- **Strengths**: Deep analysis, sophisticated reasoning
- **Cost**: Highest
- **Model ID**: `claude-opus-4-6`

### Haiku 4.5 (Fastest)
- **Speed**: Fastest responses, lowest cost
- **Use for**: Quick queries, simple tasks
- **Strengths**: Fast iteration, syntax questions
- **Cost**: Lowest
- **Model ID**: `claude-haiku-4-5-20251001`

## Specifying Models

### Using Aliases

Use friendly names:

```bash
# Use Sonnet (default)
claude --model sonnet

# Use Opus for complex reasoning
claude --model opus

# Use Haiku for quick tasks
claude --model haiku
```

### Using Full Model IDs

For specific versions:

```bash
claude --model claude-opus-4-6
```

```bash
claude --model claude-sonnet-4-5-20250929
```

## Choosing the Right Model

### Use Haiku For:

✅ **Quick Syntax Questions**
```bash
claude --model haiku -p "What's the syntax for Python list comprehension?"
```

✅ **Simple Code Generation**
```bash
claude --model haiku -p "Write a function to reverse a string"
```

✅ **Fast Iteration**
```bash
claude --model haiku
> Add error handling
> Add logging
> Add validation
```

✅ **Cost-Sensitive Operations**
```bash
# Process 100 files cheaply
for file in *.js; do
  claude --model haiku -p "Check $file for syntax errors"
done
```

### Use Sonnet For:

✅ **General Development** (Default)
```bash
claude --model sonnet
> Build a REST API with authentication
```

✅ **Code Reviews**
```bash
git diff | claude --model sonnet -p "Review this code"
```

✅ **Balanced Performance**
```bash
claude --model sonnet
> Refactor this module for better testability
```

✅ **Most Day-to-Day Tasks**
```bash
claude --model sonnet
> Help me debug this performance issue
```

### Use Opus For:

✅ **Complex Architecture**
```bash
claude --model opus
> Design a microservices architecture for a fintech platform
```

✅ **Critical Decisions**
```bash
claude --model opus
> Analyze these three database designs and recommend the best
```

✅ **Deep Code Analysis**
```bash
claude --model opus
> Analyze this codebase for security vulnerabilities
```

✅ **Sophisticated Reasoning**
```bash
claude --model opus
> Optimize this algorithm's time complexity
```

## Switching Models Mid-Session

### Using the /model Command

In an interactive session:

```
> /model opus
Switched to claude-opus-4-6

> Analyze this complex architectural decision
```

### View Current Model

```
> /model
Currently using: claude-sonnet-4-5-20250929
```

## Effort Levels

Control how thorough Claude should be:

```bash
# Low effort: Quick responses
claude --effort low

# Medium effort: Balanced (default)
claude --effort medium

# High effort: Most thorough analysis
claude --effort high
```

### Effort Level Examples

**Low Effort**: Quick draft
```bash
claude --effort low -p "Draft a README for my project"
```

**Medium Effort**: Standard quality (default)
```bash
claude --effort medium -p "Implement user authentication"
```

**High Effort**: Comprehensive analysis
```bash
claude --effort high -p "Perform a complete security audit"
```

## Fallback Models

Automatically fallback if the primary model is overloaded:

```bash
claude --model opus --fallback-model sonnet -p "Complex analysis"
```

If Opus is unavailable, automatically uses Sonnet.

> **Note**: Fallback only works with `--print` mode

## Model Configuration in Projects

### Project Settings

Create `.claude/settings.json` in your project:

```json
{
  "model": "opus",
  "effort": "high"
}
```

Now all sessions in this project use Opus by default:

```bash
cd ~/critical-project
claude  # Uses Opus automatically
```

### User-Wide Settings

Set default model for all projects:

```bash
# Edit ~/.claude/config.json
{
  "defaultModel": "sonnet",
  "defaultEffort": "medium"
}
```

## Cost Optimization Strategies

### 1. Start with Haiku, Escalate as Needed

```bash
# Try Haiku first
claude --model haiku -p "Write a sorting function"

# If unsatisfied, use Sonnet
claude --model sonnet -p "Write an optimized sorting function with tests"
```

### 2. Use Haiku for Iteration

```bash
# Initial implementation with Sonnet
claude --model sonnet
> Build a cache manager

# Quick iterations with Haiku
/model haiku
> Add a method to clear cache
> Add a method to get cache size
> Add logging
```

### 3. Reserve Opus for High-Value Tasks

```bash
# Use Opus only when it matters
claude --model opus
> Review the security implications of this authentication system
```

### 4. Budget Control

Limit spending in print mode:

```bash
claude -p "Task" --max-budget-usd 1.00 --model opus
```

## Model Capabilities Comparison

| Feature | Haiku | Sonnet | Opus |
|---------|-------|--------|------|
| **Speed** | Fastest | Fast | Moderate |
| **Cost** | Lowest | Moderate | Highest |
| **Code Generation** | Good | Excellent | Excellent |
| **Complex Reasoning** | Basic | Strong | Strongest |
| **Context Understanding** | Good | Excellent | Excellent |
| **Best For** | Quick tasks | General dev | Architecture |
| **Response Quality** | Good | Excellent | Best |

## Practical Examples

### Scenario 1: Building a Feature

```bash
# Start with Sonnet for implementation
claude --model sonnet
> Build a file upload handler with S3 integration

# Switch to Opus for security review
/model opus
> Review this upload handler for security vulnerabilities

# Switch to Haiku for quick fixes
/model haiku
> Fix the linting errors
```

### Scenario 2: Code Review Pipeline

```bash
# Quick syntax check (Haiku)
claude --model haiku -p "Check syntax in $(git diff)" > syntax-report.txt

# Thorough code review (Opus)
git diff | claude --model opus -p "Full code review" > code-review.txt
```

### Scenario 3: Documentation

```bash
# Draft with Haiku (cheap, fast)
claude --model haiku -p "Draft API docs for api.js" > draft-docs.md

# Polish with Sonnet
claude --model sonnet -p "Improve draft-docs.md" > final-docs.md
```

## Hands-On Exercise

Complete these model selection tasks:

1. **Test each model**:
   ```bash
   # Haiku
   claude --model haiku -p "Explain async/await in one sentence"

   # Sonnet
   claude --model sonnet -p "Explain async/await with examples"

   # Opus
   claude --model opus -p "Explain async/await, common pitfalls, and best practices"
   ```

2. **Interactive model switching**:
   ```bash
   claude --model haiku
   > Create a basic TODO app component
   /model sonnet
   > Add state management
   /model opus
   > Optimize for performance and accessibility
   /exit
   ```

3. **Project-specific model**:
   ```bash
   mkdir ~/test-project && cd ~/test-project
   mkdir -p .claude
   echo '{"model": "opus"}' > .claude/settings.json
   claude
   > What model am I using?
   /exit
   ```

4. **Fallback example**:
   ```bash
   claude --model opus --fallback-model sonnet -p "Analyze code complexity"
   ```

## Summary

You've learned:
- ✅ The three Claude models (Opus, Sonnet, Haiku)
- ✅ When to use each model
- ✅ How to switch models with `--model` and `/model`
- ✅ Effort levels for controlling thoroughness
- ✅ Fallback models for reliability
- ✅ Cost optimization strategies
- ✅ Project-specific model configuration

## Next Steps

Continue to **[Module 06: Tools & Permissions](./06-tools-permissions.md)** to learn how to control Claude's capabilities.

## Additional Resources

- [Claude Model Comparison](https://docs.anthropic.com/models)
- [Pricing Calculator](https://www.anthropic.com/pricing)
- Model aliases: `opus`, `sonnet`, `haiku`

---

**Navigation**: [← Sessions](./04-sessions.md) | [Index](./00-index.md) | [Next: Tools & Permissions →](./06-tools-permissions.md)
