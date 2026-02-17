# Module 10: Custom Agents

## Learning Objectives

- Understand Claude Code's agent system
- Create custom agents with specialized behaviors
- Configure agent tools and permissions
- Use the `--agent` flag to invoke agents
- Define multiple agents with `--agents`
- Build agents using APS (Agnostic Prompt Standard)
- Manage agent configurations in projects

## Prerequisites

- Completed [Module 09: Plugins](./09-plugins.md)
- Understanding of APS format from [Module 08: Skills](./08-skills.md)
- Familiarity with YAML and markdown

## What are Custom Agents?

**Agents** are specialized versions of Claude with:
- **Custom instructions**: Specific behavioral rules
- **Tailored tools**: Limited or expanded tool access
- **Focused expertise**: Optimized for particular tasks
- **Consistent behavior**: Reproducible results

### Use Cases for Custom Agents

- **Code reviewer**: Only reads files, provides feedback
- **Documentation writer**: Reads code, writes docs, no code changes
- **Test generator**: Reads code, writes tests
- **Refactoring agent**: Reads and edits code, follows specific patterns
- **Security auditor**: Analyzes code for vulnerabilities

## Agent Files

Agents are defined in `.claude/agents/` using markdown frontmatter:

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Grep, Glob
model: sonnet
permissionMode: default
---

<instructions>
You MUST read all specified files before providing feedback.
You MUST identify bugs, security issues, and code smells.
You MUST provide specific, actionable suggestions.
You MUST NOT modify any files.
You SHOULD explain your reasoning for each suggestion.
You MAY ask clarifying questions about architecture.
</instructions>
```

## Using Custom Agents

### Invoke with --agent

```bash
claude --agent code-reviewer
> Review src/auth.js for security issues
```

Claude behaves according to the `code-reviewer` agent's configuration.

### Inline Agent Definition

```bash
claude --agents '{"reviewer": {"description": "Reviews code", "prompt": "You are a code reviewer..."}}'
```

### Project-Default Agent

Set default agent in `.claude/settings.json`:

```json
{
  "agent": "code-reviewer"
}
```

All sessions in this project use the code-reviewer agent by default.

## Creating Custom Agents

### Example 1: Documentation Writer

Create `.claude/agents/doc-writer.md`:

```markdown
---
name: doc-writer
description: Generates comprehensive documentation from code
tools: Read, Write, Glob, Grep
model: sonnet
permissionMode: acceptEdits
---

<instructions>
You MUST read source files before generating documentation.
You MUST create clear, comprehensive documentation.
You MUST include code examples for public APIs.
You MUST use proper markdown formatting.
You MUST write documentation to a docs/ directory.
You SHOULD include usage examples.
You SHOULD document edge cases and error conditions.
You MAY create diagrams using mermaid syntax.
</instructions>

<constants>
DOC_TEMPLATE: TEXT<<
# Module: {MODULE_NAME}

## Overview
{OVERVIEW}

## API Reference
{API_REFERENCE}

## Usage Examples
{EXAMPLES}

## Error Handling
{ERROR_HANDLING}
>>
</constants>
```

Usage:

```bash
claude --agent doc-writer
> Generate documentation for src/api/
```

### Example 2: Test Generator

Create `.claude/agents/test-generator.md`:

```markdown
---
name: test-generator
description: Generates comprehensive test suites
tools: Read, Write, Glob, Bash
model: sonnet
permissionMode: acceptEdits
---

<instructions>
You MUST read the source file before generating tests.
You MUST create tests for all public functions and methods.
You MUST include edge cases and error scenarios.
You MUST use the project's existing test framework.
You MUST place tests in the appropriate test directory.
You SHOULD achieve high code coverage.
You SHOULD include setup and teardown when needed.
You MAY run tests after creation to verify they pass.
</instructions>

<constants>
TEST_PATTERNS: YAML<<
unit_tests:
  - happy_path
  - edge_cases
  - error_handling
  - boundary_conditions
integration_tests:
  - api_interactions
  - database_operations
  - external_services
>>
</constants>
```

Usage:

```bash
claude --agent test-generator
> Generate tests for src/utils/parser.js
```

### Example 3: Security Auditor

Create `.claude/agents/security-auditor.md`:

```markdown
---
name: security-auditor
description: Audits code for security vulnerabilities
tools: Read, Grep, Glob
model: opus
permissionMode: default
disallowedTools: Write, Edit, Bash
---

<instructions>
You MUST scan for OWASP Top 10 vulnerabilities.
You MUST identify SQL injection risks.
You MUST flag XSS vulnerabilities.
You MUST detect insecure authentication patterns.
You MUST check for hardcoded secrets.
You MUST report security issues with severity levels.
You MUST provide remediation guidance.
You MUST NOT modify any code.
You SHOULD check dependencies for known vulnerabilities.
You SHOULD flag insecure cryptographic practices.
</instructions>

<constants>
VULNERABILITY_CATEGORIES: YAML<<
critical:
  - sql_injection
  - command_injection
  - authentication_bypass
  - hardcoded_credentials
high:
  - xss
  - csrf
  - insecure_deserialization
medium:
  - information_disclosure
  - weak_cryptography
  - missing_auth_checks
low:
  - security_misconfiguration
  - insufficient_logging
>>
</constants>

<formats>
<format id="SECURITY_REPORT" name="Security Audit Report" purpose="Present security findings">
# Security Audit Report

## Executive Summary
<SUMMARY>

## Critical Issues (Immediate Action Required)
<CRITICAL_ISSUES>

## High Priority Issues
<HIGH_ISSUES>

## Medium Priority Issues
<MEDIUM_ISSUES>

## Recommendations
<RECOMMENDATIONS>

WHERE:
- <SUMMARY> is String brief overview of security posture.
- <CRITICAL_ISSUES> is Markdown list of critical vulnerabilities.
- <HIGH_ISSUES> is Markdown list of high-priority vulnerabilities.
- <MEDIUM_ISSUES> is Markdown list of medium-priority issues.
- <RECOMMENDATIONS> is Markdown list of remediation steps.
</format>
</formats>
```

Usage:

```bash
claude --agent security-auditor
> Audit the authentication system in src/auth/
```

### Example 4: Refactoring Specialist

Create `.claude/agents/refactor-specialist.md`:

```markdown
---
name: refactor-specialist
description: Refactors code following clean code principles
tools: Read, Edit, Glob, Grep, Bash
model: sonnet
permissionMode: plan
---

<instructions>
You MUST read existing code before refactoring.
You MUST preserve existing functionality.
You MUST write tests before refactoring if none exist.
You MUST run tests after refactoring to verify behavior.
You MUST follow clean code principles (SOLID, DRY, KISS).
You MUST improve code readability and maintainability.
You SHOULD extract complex logic into named functions.
You SHOULD remove code duplication.
You SHOULD improve variable and function names.
You MAY suggest architectural improvements.
</instructions>

<constants>
REFACTORING_PATTERNS: YAML<<
extract_method:
  - long_functions
  - duplicated_code
  - complex_conditionals
rename:
  - unclear_variable_names
  - misleading_function_names
simplify:
  - nested_conditionals
  - complex_boolean_logic
  - large_parameter_lists
>>
</constants>
```

Usage:

```bash
claude --agent refactor-specialist
> Refactor src/data-processor.js
```

## Agent Configuration Options

### Frontmatter Fields

- **name** (required): Unique identifier for the agent
- **description** (required): Brief description of agent's purpose
- **tools**: Comma-separated list of allowed tools
- **model**: Claude model to use (opus, sonnet, haiku)
- **permissionMode**: Permission behavior (default, acceptEdits, dontAsk, plan)
- **disallowedTools**: Tools to explicitly block
- **skills**: Skills available to this agent
- **hooks**: Lifecycle hooks to enable

Example with all fields:

```markdown
---
name: full-example
description: Example showing all configuration options
tools: Read, Write, Edit, Bash, Glob, Grep
model: opus
permissionMode: plan
disallowedTools: Task
skills: commit, review-pr
hooks: pre-tool-call, post-tool-call
---
```

## Multiple Agents in One Project

Define multiple specialized agents:

```
.claude/agents/
├── reviewer.md          # Code review agent
├── doc-writer.md        # Documentation agent
├── test-generator.md    # Test creation agent
└── security-auditor.md  # Security analysis agent
```

Switch between them:

```bash
# Use reviewer
claude --agent reviewer
> Review this PR

# Use test-generator
claude --agent test-generator
> Generate tests for new features

# Use security-auditor
claude --agent security-auditor
> Audit for vulnerabilities
```

## Agent Composition

### Agent Handoffs

One agent can delegate to another:

```markdown
<instructions>
You MUST review code first.
If security issues are found, you SHOULD suggest using the security-auditor agent.
</instructions>
```

In conversation:

```
> Review src/auth.js

Claude: I've identified potential security issues. I recommend
running the security-auditor agent for a thorough security review:

  claude --agent security-auditor
  > Audit src/auth.js
```

## Best Practices for Agents

### 1. Single Responsibility

Each agent should have one clear purpose:

✅ **Good**: `test-generator` - generates tests
❌ **Bad**: `code-helper` - does everything

### 2. Appropriate Tools

Grant only necessary tools:

```markdown
# Documentation writer doesn't need Bash
tools: Read, Write, Glob, Grep

# Security auditor shouldn't modify code
tools: Read, Grep, Glob
disallowedTools: Write, Edit, Bash
```

### 3. Clear Instructions

Be specific and unambiguous:

```markdown
<instructions>
You MUST read the file before generating tests.
You MUST use Jest as the test framework.
You MUST place tests in __tests__/ directory.
You MUST achieve at least 80% code coverage.
</instructions>
```

### 4. Use Plan Mode for Risky Operations

```markdown
permissionMode: plan
```

User reviews the plan before execution.

### 5. Select Appropriate Model

```markdown
# Use opus for complex analysis
model: opus

# Use sonnet for balanced tasks
model: sonnet

# Use haiku for quick, simple tasks
model: haiku
```

## Practical Agent Scenarios

### Scenario 1: CI/CD Pipeline

Create specialized agents for each stage:

```bash
# Code review agent
claude --agent reviewer
> Review PR #123

# Test generation agent
claude --agent test-generator
> Generate tests for new features

# Security audit agent
claude --agent security-auditor
> Audit for vulnerabilities

# Documentation agent
claude --agent doc-writer
> Update documentation
```

### Scenario 2: Onboarding New Developers

```markdown
---
name: onboarding-assistant
description: Helps new developers understand the codebase
tools: Read, Glob, Grep
model: sonnet
permissionMode: default
disallowedTools: Write, Edit, Bash
---

<instructions>
You MUST provide clear, beginner-friendly explanations.
You MUST identify the main entry points of the application.
You MUST explain the project structure and architecture.
You MUST highlight important conventions and patterns.
You SHOULD provide examples from the codebase.
You SHOULD suggest where to start making contributions.
You MAY create diagrams to illustrate architecture.
</instructions>
```

### Scenario 3: Code Migration

```markdown
---
name: migration-specialist
description: Migrates code from one technology to another
tools: Read, Write, Edit, Bash, Glob, Grep
model: opus
permissionMode: plan
---

<instructions>
You MUST understand the existing code before migrating.
You MUST preserve all functionality during migration.
You MUST create equivalent tests in the new technology.
You MUST document migration decisions and trade-offs.
You MUST run tests to verify migration success.
You SHOULD migrate incrementally, not all at once.
You SHOULD provide rollback guidance if needed.
</instructions>
```

## Hands-On Exercise

Complete these custom agent tasks:

1. **Create a simple agent**:
   ```bash
   mkdir -p .claude/agents

   cat > .claude/agents/analyzer.md << 'EOF'
   ---
   name: analyzer
   description: Analyzes code complexity
   tools: Read, Grep, Glob
   model: sonnet
   permissionMode: default
   ---

   <instructions>
   You MUST read specified files.
   You MUST analyze cyclomatic complexity.
   You MUST identify functions over 20 lines.
   You MUST suggest simplifications.
   </instructions>
   EOF

   claude --agent analyzer
   > Analyze src/ for complexity
   /exit
   ```

2. **Create a documentation agent**:
   ```bash
   cat > .claude/agents/docs.md << 'EOF'
   ---
   name: docs
   description: Writes documentation
   tools: Read, Write, Glob
   model: sonnet
   permissionMode: acceptEdits
   ---

   <instructions>
   You MUST read source files.
   You MUST create comprehensive docs.
   You MUST use markdown format.
   You MUST include examples.
   </instructions>
   EOF

   claude --agent docs
   > Document src/index.js
   /exit
   ```

3. **Create a read-only reviewer**:
   ```bash
   cat > .claude/agents/safe-reviewer.md << 'EOF'
   ---
   name: safe-reviewer
   description: Reviews without modifying
   tools: Read, Grep, Glob
   model: sonnet
   permissionMode: default
   disallowedTools: Write, Edit, Bash
   ---

   <instructions>
   You MUST NOT modify any files.
   You MUST provide actionable feedback.
   You MUST identify potential bugs.
   </instructions>
   EOF

   claude --agent safe-reviewer
   > Review everything in src/
   /exit
   ```

4. **Set a default agent for the project**:
   ```bash
   mkdir -p .claude
   cat > .claude/settings.json << 'EOF'
   {
     "agent": "analyzer"
   }
   EOF

   claude
   > What agent am I using?
   /exit
   ```

## Summary

You've learned:
- ✅ What custom agents are and their use cases
- ✅ Creating agents in `.claude/agents/`
- ✅ Configuring tools, models, and permissions
- ✅ Using agents with `--agent` flag
- ✅ Building specialized agents (reviewer, test-generator, etc.)
- ✅ Agent composition and handoffs
- ✅ Best practices for agent design
- ✅ Project-default agents

## Next Steps

Continue to **[Module 11: Hooks](./11-hooks.md)** to learn about event-driven automation.

## Additional Resources

- Agent directory: `.claude/agents/`
- [APS Specification](https://github.com/chris-buckley/agnostic-prompt-standard)
- Use `--agent` to invoke agents

---

**Navigation**: [← Plugins](./09-plugins.md) | [Index](./00-index.md) | [Next: Hooks →](./11-hooks.md)
