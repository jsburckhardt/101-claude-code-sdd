# Claude Code Workshop: Software-Defined Delivery

A comprehensive workshop teaching Claude Code from installation to advanced features, designed for Software-Defined Delivery (SDD) workflows.

## 🎯 Overview

This repository contains a progressive 13-module workshop (00-12) that guides you through mastering Claude Code - Anthropic's official CLI for Claude. Each module builds on previous concepts with hands-on exercises and practical examples.

## 📚 Workshop Modules

The workshop is organized into four learning tiers:

### Foundation (Modules 01-03)
- **01-installation.md** - Setting up Claude Code
- **02-interactive-mode.md** - Using the REPL interface
- **03-print-mode.md** - Non-interactive CLI usage

### Core Concepts (Modules 04-06)
- **04-sessions.md** - Managing conversation sessions
- **05-model-selection.md** - Choosing and configuring models
- **06-tools-and-permissions.md** - Understanding tool execution and permission modes

### Extensibility (Modules 07-10)
- **07-mcp-integration.md** - Model Context Protocol servers
- **08-skills.md** - Custom skills and slash commands
- **09-plugins.md** - Extending functionality with plugins
- **10-custom-agents.md** - Building custom agents with APS

### Advanced Features (Modules 11-12)
- **11-hooks.md** - Event-driven automation
- **12-advanced-features.md** - Power user techniques

📍 **Start here**: [Workshop Index](docs/workshop/00-index.md)

## 🤖 Agent System

This repository uses a three-tier agent architecture for workshop management:

### 1. Content Creation Layer
- `workshop-content-creator` - Generates/updates workshop modules
- Follows progressive structure and APS v1.0 format
- Output: Markdown files in `docs/workshop/`

### 2. Validation Orchestration Layer
- `workshop-validator` - Orchestrates parallel validation
- Discovers all modules and dispatches validators
- Aggregates results into comprehensive reports

### 3. Parallel Validation Layer
- `module-validator` - Validates individual modules
- Checks: structure, markdown, CLI commands, content quality, links
- Returns structured results with errors/warnings/recommendations

### Configuration

All agent behaviors and workflows are defined in **[AGENTS.md](AGENTS.md)** - an APS v1.1.11 compliant agent specification that provides:
- ✅ Structured behavioral rules
- ✅ Workshop conventions and standards
- ✅ Executable validation workflows
- ✅ Module creation templates
- ✅ Critical issue tracking

## 📋 Repository Structure

```
.
├── AGENTS.md                    # Master agent specification (APS v1.1.11)
├── docs/
│   └── workshop/                # Workshop modules (00-12)
│       ├── 00-index.md
│       ├── 01-installation.md
│       └── ...
├── .claude/
│   ├── agents/                  # Custom APS agents
│   │   ├── aps-v1.1.11.md      # APS agent generator
│   │   ├── workshop-content-creator.md
│   │   ├── workshop-validator.md
│   │   └── module-validator.md
│   └── skills/
│       └── agnostic-prompt-standard/  # APS v1.0 framework
│           ├── SKILL.md
│           ├── references/      # Normative spec
│           └── platforms/       # Platform adapters
└── .devcontainer/               # Development container config
```

## 🚀 Getting Started

### Prerequisites
- Claude Code installed (see Module 01 for installation instructions)
- Git for cloning the repository
- A code editor (VS Code recommended)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd 101-claude-code-sdd
   ```

2. **Start the workshop**
   - Open [docs/workshop/00-index.md](docs/workshop/00-index.md)
   - Follow modules sequentially (01 → 02 → 03 → ...)
   - Complete hands-on exercises in each module

3. **Use Claude Code for assistance**
   ```bash
   # Interactive mode
   claude

   # Or use this repository as context
   claude --continue "Help me with module 3"
   ```

## 🛠️ For Contributors

### Module Quality Standards

All workshop modules must meet these criteria:
- ✅ All 9 required sections present (see AGENTS.md)
- ✅ Proper heading hierarchy
- ✅ Code blocks with language specifiers
- ✅ Valid internal links
- ✅ Accurate CLI commands (verified against official docs)
- ✅ Clear learning objectives
- ✅ Hands-on exercises with step-by-step instructions
- ✅ Navigation footer with working links

### Known Critical Issues

⚠️ **Module 01**: Invalid authentication commands documented (needs fix)
⚠️ **Module 02**: Incorrect permission mode documentation (needs fix)

See [AGENTS.md](AGENTS.md) `CRITICAL_ISSUES` constant for full details.

### Validation Workflow

To validate modules after changes:

1. Use the `validate_workshop` process from AGENTS.md
2. Or manually run parallel validation with module-validator agents
3. Fix any errors/warnings before committing

### Creating New Agents

Use the APS v1.1.11 framework:

```bash
# The aps-v1-1-11 agent generates new APS-compliant agents
# Supports Claude Code and VS Code Copilot formats
```

Reference: [.claude/skills/agnostic-prompt-standard/](/.claude/skills/agnostic-prompt-standard/)

## 📖 Documentation

- **[AGENTS.md](AGENTS.md)** - Master agent specification (APS v1.1.11 format)
- **[Workshop Index](docs/workshop/00-index.md)** - Start here for learning

## 🔗 Resources

- [Claude Code Official Docs](https://docs.anthropic.com/claude-code)
- [Agnostic Prompt Standard (APS) v1.0](https://github.com/chris-buckley/agnostic-prompt-standard)
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/)

## 📝 License

[Add your license here]

## 🤝 Contributing

Contributions welcome! Please:
1. Follow the module structure conventions
2. Validate changes before submitting PRs
3. Reference AGENTS.md for standards and workflows
4. Ensure CLI commands are accurate and tested

---

**Current Status**: ⚠️ Active Development
- 13 modules complete (00-12)
- 2 critical documentation issues pending fixes
- Validation system operational
- Latest validation: Pass with warnings (5 errors, 31 warnings)
