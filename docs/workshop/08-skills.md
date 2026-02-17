# Module 08: Skills

## Learning Objectives

- Understand Claude Code skills (slash commands)
- Use built-in skills effectively
- Create custom skills
- Structure skill files with APS (Agnostic Prompt Standard)
- Share and reuse skills across projects
- Disable skills when needed

## Prerequisites

- Completed [Module 07: MCP Integration](./07-mcp-integration.md)
- Basic understanding of markdown and YAML

## What are Skills?

**Skills** are reusable AI workflows invoked with slash commands (e.g., `/commit`, `/review-pr`). They provide:

- **Consistency**: Standardized prompts for common tasks
- **Reusability**: Share workflows across projects and teams
- **Discoverability**: Use `/help` to see available skills
- **Customization**: Create your own skills for repetitive tasks

## Using Skills

### View Available Skills

```bash
claude
> /help
```

Shows all available skills and built-in commands.

### Invoking Skills

Skills are invoked with a forward slash:

```
> /commit
```

Claude executes the commit skill, which:
1. Reviews staged changes
2. Generates a commit message
3. Creates the commit

### Skills with Arguments

```
> /review-pr 123
```

Passes `123` as an argument to the review-pr skill.

## Built-In Skills

Common built-in skills (availability may vary):

### `/commit`

Creates a git commit with an AI-generated message:

```
> /commit
```

Claude:
1. Runs `git status` and `git diff`
2. Analyzes changes
3. Generates a conventional commit message
4. Stages and commits changes

### `/review-pr`

Reviews a GitHub pull request:

```
> /review-pr 123
```

Or with URL:

```
> /review-pr https://github.com/user/repo/pull/123
```

### `/pdf`

Works with PDF files:

```
> /pdf analyze document.pdf
```

## Skill Locations

Skills are discovered in:

1. **Built-in skills**: Shipped with Claude Code
2. **User skills**: `~/.claude/skills/`
3. **Project skills**: `.claude/skills/` or `.github/skills/`

## Creating Custom Skills

### Skill File Structure

Skills are defined in markdown files using the Agnostic Prompt Standard (APS):

```markdown
---
name: my-skill
description: Brief description of what this skill does
---

<instructions>
You MUST do exactly what the user asks.
You SHOULD provide clear explanations.
You MAY ask clarifying questions if needed.
</instructions>

<constants>
EXAMPLE_CONSTANT: "value"
</constants>

<input>
The user's request and any arguments provided to the skill.
</input>
```

### Example: Code Review Skill

Create `.claude/skills/review/SKILL.md`:

```markdown
---
name: review
description: Perform a thorough code review of specified files
---

<instructions>
You MUST read all specified files before reviewing.
You MUST identify bugs, security issues, and code smells.
You MUST suggest concrete improvements with examples.
You MUST organize feedback by severity (critical, important, minor).
You SHOULD explain the reasoning behind each suggestion.
You MAY ask clarifying questions about the codebase context.
</instructions>

<constants>
REVIEW_CATEGORIES: YAML<<
critical:
  - security_vulnerabilities
  - data_loss_risks
  - crash_bugs
important:
  - performance_issues
  - code_quality
  - maintainability
minor:
  - style_inconsistencies
  - documentation
  - naming
>>
</constants>

<formats>
<format id="REVIEW_REPORT" name="Code Review Report" purpose="Present structured code review findings">
# Code Review: <FILE_NAME>

## Critical Issues
<CRITICAL_ISSUES>

## Important Issues
<IMPORTANT_ISSUES>

## Minor Issues
<MINOR_ISSUES>

## Strengths
<STRENGTHS>

## Summary
<SUMMARY>

WHERE:
- <FILE_NAME> is String path to reviewed file.
- <CRITICAL_ISSUES> is Markdown list of critical problems requiring immediate attention.
- <IMPORTANT_ISSUES> is Markdown list of important improvements.
- <MINOR_ISSUES> is Markdown list of minor suggestions.
- <STRENGTHS> is Markdown list of well-implemented aspects.
- <SUMMARY> is String overall assessment (1-2 sentences).
</format>
</formats>

<input>
User specifies files to review and optional focus areas.
</input>
```

### Using Your Custom Skill

```bash
claude
> /review src/auth.js
```

Claude executes your custom review skill.

### Example: Documentation Generator

Create `.claude/skills/docs/SKILL.md`:

```markdown
---
name: docs
description: Generate comprehensive documentation for code files
---

<instructions>
You MUST read the specified file before generating documentation.
You MUST include function signatures, parameters, and return types.
You MUST provide usage examples for each public function.
You MUST document error cases and edge conditions.
You SHOULD use the language's standard documentation format.
You MAY infer types from usage if not explicitly typed.
</instructions>

<constants>
DOC_SECTIONS: YAML<<
- overview
- api_reference
- examples
- error_handling
- see_also
>>
</constants>

<input>
User specifies the file to document and optional output format (markdown, JSDoc, etc.)
</input>
```

Usage:

```
> /docs lib/api.js
```

## Skill Arguments

### Accessing Arguments

Skills receive user input and arguments:

```
> /my-skill arg1 arg2 --flag value
```

In the skill, arguments are available in `<input>`.

### Example: Parameterized Skill

Create `.claude/skills/test/SKILL.md`:

```markdown
---
name: test
description: Run tests for specified file or directory
---

<instructions>
You MUST determine the test framework from package.json or project structure.
You MUST run the appropriate test command for the specified target.
You MUST analyze test output for failures and errors.
You SHOULD suggest fixes for failing tests.
</instructions>

<input>
User provides:
- Target: file path, directory, or "all" for entire test suite
- Optional flags: --watch, --coverage, --verbose
</input>
```

Usage:

```
> /test src/auth.test.js --coverage
```

## Skill Discovery and Organization

### Nested Skills

Organize skills in subdirectories:

```
.claude/skills/
├── code-quality/
│   └── SKILL.md (name: lint)
├── git/
│   └── SKILL.md (name: commit)
└── docs/
    └── SKILL.md (name: generate-docs)
```

Invoke as:

```
> /lint
> /commit
> /generate-docs
```

### Skill Naming

- Use kebab-case: `my-skill`
- Be descriptive: `review-pr` not `rp`
- Avoid conflicts with built-in commands

## Disabling Skills

### Disable All Skills

```bash
claude --disable-slash-commands
```

Skills (slash commands) are disabled, but Claude still works normally.

### Project-Level Disable

In `.claude/settings.json`:

```json
{
  "disableSlashCommands": true
}
```

## Sharing Skills

### Team Skills Repository

Create a shared skills repository:

```
team-skills/
├── .claude/
│   └── skills/
│       ├── pr-review/
│       │   └── SKILL.md
│       ├── deploy-check/
│       │   └── SKILL.md
│       └── docs-gen/
│           └── SKILL.md
```

Team members clone and symlink:

```bash
git clone git@github.com:company/team-skills.git ~/team-skills
ln -s ~/team-skills/.claude/skills ~/.claude/skills/team
```

### Package Skills

Publish skills as npm packages:

```bash
npm publish @mycompany/claude-skills
```

Users install:

```bash
npm install -g @mycompany/claude-skills
```

## Advanced Skill Features

### Multi-Step Workflows

Use `<processes>` for complex workflows:

```markdown
<processes>
<process id="review_and_test" name="Review and Test">
USE `Read` where: file_path=TARGET_FILE
CAPTURE FILE_CONTENT from `Read`
SET ISSUES := <REVIEW_RESULTS> (from "Agent Inference" using FILE_CONTENT)
USE `Bash` where: command="npm test " + TARGET_FILE
CAPTURE TEST_RESULTS from `Bash`
IF TEST_RESULTS contains "FAIL":
  RETURN: format="REVIEW_WITH_FAILURES"
RETURN: format="REVIEW_CLEAN"
</process>
</processes>
```

### Conditional Logic

```markdown
<processes>
<process id="conditional_action" name="Conditional Action">
IF FILE_TYPE = "javascript":
  USE `Bash` where: command="eslint " + FILE_PATH
IF FILE_TYPE = "python":
  USE `Bash` where: command="pylint " + FILE_PATH
</process>
</processes>
```

## Practical Skill Examples

### Skill: API Client Generator

```markdown
---
name: api-client
description: Generate a typed API client from OpenAPI spec
---

<instructions>
You MUST read the OpenAPI/Swagger specification file.
You MUST generate TypeScript interfaces for all schemas.
You MUST create client methods for each endpoint.
You MUST include JSDoc comments with examples.
You SHOULD organize by API tags or paths.
</instructions>

<input>
User provides path to OpenAPI spec file and optional output directory.
</input>
```

### Skill: Deployment Checklist

```markdown
---
name: deploy-check
description: Run pre-deployment checks and generate checklist
---

<instructions>
You MUST verify all tests pass.
You MUST check for uncommitted changes.
You MUST validate environment variables are documented.
You MUST check for security vulnerabilities (npm audit).
You MUST verify build succeeds.
You SHOULD check for TODO/FIXME comments in changed files.
</instructions>

<input>
User may specify deployment environment (staging, production).
</input>
```

## Hands-On Exercise

Complete these skill tasks:

1. **Use a built-in skill** (if available):
   ```bash
   # Stage some changes
   echo "console.log('test')" >> test.js
   git add test.js

   claude
   > /commit
   /exit
   ```

2. **Create a simple skill**:
   ```bash
   mkdir -p ~/.claude/skills/hello
   cat > ~/.claude/skills/hello/SKILL.md << 'EOF'
   ---
   name: hello
   description: A simple greeting skill
   ---

   <instructions>
   You MUST greet the user warmly.
   You SHOULD include the current time.
   </instructions>

   <input>
   User may provide their name as an argument.
   </input>
   EOF

   claude
   > /hello
   > /hello Alice
   /exit
   ```

3. **Create a code analysis skill**:
   ```bash
   mkdir -p ~/.claude/skills/analyze
   cat > ~/.claude/skills/analyze/SKILL.md << 'EOF'
   ---
   name: analyze
   description: Analyze code complexity and quality
   ---

   <instructions>
   You MUST read the specified file.
   You MUST assess cyclomatic complexity.
   You MUST identify code smells.
   You MUST suggest refactoring opportunities.
   </instructions>

   <input>
   User provides a file path to analyze.
   </input>
   EOF

   # Create a test file
   cat > complex.js << 'EOF'
   function process(x) {
     if (x > 10) {
       if (x < 20) {
         for (let i = 0; i < x; i++) {
           if (i % 2 === 0) {
             console.log(i);
           }
         }
       }
     }
   }
   EOF

   claude
   > /analyze complex.js
   /exit
   ```

4. **View all skills**:
   ```bash
   claude
   > /help
   /exit
   ```

## Summary

You've learned:
- ✅ What skills (slash commands) are
- ✅ Using built-in skills like `/commit` and `/review-pr`
- ✅ Creating custom skills with APS format
- ✅ Skill file structure and organization
- ✅ Passing arguments to skills
- ✅ Sharing skills across teams
- ✅ Disabling skills with `--disable-slash-commands`
- ✅ Advanced skill features (processes, conditions)

## Next Steps

Continue to **[Module 09: Plugins](./09-plugins.md)** to learn how to extend Claude Code with plugins.

## Additional Resources

- [Agnostic Prompt Standard (APS)](https://github.com/chris-buckley/agnostic-prompt-standard)
- Skills directory: `~/.claude/skills/`
- Use `/help` to discover skills

---

**Navigation**: [← MCP Integration](./07-mcp-integration.md) | [Index](./00-index.md) | [Next: Plugins →](./09-plugins.md)
