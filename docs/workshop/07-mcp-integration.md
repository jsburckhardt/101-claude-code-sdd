# Module 07: MCP Integration

## Learning Objectives

- Understand Model Context Protocol (MCP)
- Configure MCP servers
- Use built-in MCP servers (Exa, Perplexity, Microsoft Docs)
- Create custom MCP server configurations
- Manage multiple MCP servers
- Integrate external tools and data sources

## Prerequisites

- Completed [Module 06: Tools & Permissions](./06-tools-permissions.md)
- Basic understanding of APIs and integrations

## What is MCP?

**Model Context Protocol (MCP)** is a standardized way to connect Claude to external tools, APIs, and data sources. MCP servers provide:

- **Tools**: Functions Claude can call (e.g., search, fetch data)
- **Resources**: Data Claude can read (e.g., databases, files)
- **Prompts**: Pre-defined templates for common tasks

### Why Use MCP?

- 🔌 **Extend capabilities**: Add functionality beyond built-in tools
- 📊 **Access data**: Connect to databases, APIs, file systems
- 🔧 **Custom integrations**: Build your own MCP servers
- 🌐 **Web access**: Search and fetch web content
- 📚 **Knowledge bases**: Access documentation, wikis, internal docs

## Built-In MCP Servers

Claude Code includes several MCP servers:

### Exa (Web Search & Code Search)

```bash
# Exa provides web search and code context
claude --mcp-config exa
```

**Available tools**:
- `web_search_exa`: Search the web
- `company_research_exa`: Research companies
- `get_code_context_exa`: Find code examples

### Perplexity (AI Search)

```bash
# Perplexity provides AI-powered search
claude --mcp-config perplexity
```

**Available tools**:
- `perplexity_ask`: Ask questions with web-augmented answers

### Microsoft Docs

```bash
# Microsoft Docs provides documentation search
claude --mcp-config microsoft-docs
```

**Available tools**:
- `microsoft_docs_search`: Search Microsoft documentation
- `microsoft_code_sample_search`: Find code samples
- `microsoft_docs_fetch`: Fetch full documentation pages

## Using MCP Servers

### Basic Usage

Enable an MCP server for your session:

```bash
claude --mcp-config microsoft-docs
> How do I use Azure Functions?
```

Claude automatically uses the `microsoft_docs_search` tool to find relevant documentation.

### Multiple MCP Servers

Load multiple servers:

```bash
claude --mcp-config exa --mcp-config perplexity
> Research the latest React patterns
```

Claude can use tools from both Exa and Perplexity.

### Strict MCP Configuration

Only use specified MCP servers (ignore others):

```bash
claude --mcp-config exa --strict-mcp-config
```

Disables all other MCP servers, using only Exa.

## MCP Configuration Files

### Default Configuration

Claude Code looks for MCP config in:
- `~/.claude/mcp.json` (user-level)
- `.claude/mcp.json` (project-level)

### Configuration Format

Example `~/.claude/mcp.json`:

```json
{
  "mcpServers": {
    "exa": {
      "command": "npx",
      "args": ["-y", "@exa/mcp-server"],
      "env": {
        "EXA_API_KEY": "your-api-key"
      }
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token"
      }
    }
  }
}
```

### Custom MCP Configuration

Pass a custom config file:

```bash
claude --mcp-config ./custom-mcp.json
```

Or inline JSON:

```bash
claude --mcp-config '{"mcpServers": {...}}'
```

## Configuring MCP Servers

Use the `mcp` command to manage configuration:

### View Configured Servers

```bash
claude mcp list
```

Shows all configured MCP servers.

### Add a Server

```bash
claude mcp add exa
```

Prompts for configuration (API keys, etc.)

### Remove a Server

```bash
claude mcp remove exa
```

### Test a Server

```bash
claude mcp test exa
```

Verifies the server is working correctly.

## Practical MCP Examples

### Example 1: Web Research

```bash
claude --mcp-config exa
> Research the latest trends in serverless architecture
```

Claude uses Exa to search the web and synthesize current information.

### Example 2: Code Discovery

```bash
claude --mcp-config exa
> Find examples of using React Server Components with streaming
```

Uses `get_code_context_exa` to find relevant code examples.

### Example 3: Microsoft Documentation

```bash
claude --mcp-config microsoft-docs
> Show me how to implement Azure AD authentication in a Node.js app
```

Searches Microsoft Learn for official documentation and code samples.

### Example 4: Company Research

```bash
claude --mcp-config exa
> Research Anthropic's approach to AI safety
```

Uses company research tools to gather information.

## Project-Specific MCP Configuration

### .claude/mcp.json

Create project-specific MCP config:

```bash
mkdir -p ~/my-project/.claude
cat > ~/my-project/.claude/mcp.json << 'EOF'
{
  "mcpServers": {
    "exa": {
      "command": "npx",
      "args": ["-y", "@exa/mcp-server"],
      "env": {
        "EXA_API_KEY": "project-specific-key"
      }
    }
  }
}
EOF
```

Now all sessions in `~/my-project` use this MCP configuration:

```bash
cd ~/my-project
claude
# Automatically loads .claude/mcp.json
```

## Custom MCP Servers

### Installing Third-Party Servers

Many MCP servers are available on npm:

```bash
# Install GitHub MCP server
npm install -g @modelcontextprotocol/server-github
```

Configure in `~/.claude/mcp.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "mcp-server-github",
      "env": {
        "GITHUB_TOKEN": "your_token"
      }
    }
  }
}
```

### Building Your Own MCP Server

Create a custom MCP server (TypeScript example):

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server({
  name: "my-custom-server",
  version: "1.0.0"
}, {
  capabilities: {
    tools: {}
  }
});

server.setRequestHandler("tools/list", async () => ({
  tools: [{
    name: "my_tool",
    description: "My custom tool",
    inputSchema: {
      type: "object",
      properties: {
        query: { type: "string" }
      }
    }
  }]
}));

server.setRequestHandler("tools/call", async (request) => {
  if (request.params.name === "my_tool") {
    // Implement your tool logic
    return {
      content: [{
        type: "text",
        text: `Result for: ${request.params.arguments.query}`
      }]
    };
  }
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

## Environment Variables and Secrets

### Storing API Keys Securely

Store secrets in environment variables:

```bash
export EXA_API_KEY="your-api-key"
export GITHUB_TOKEN="ghp_your_token"
```

Reference in MCP config:

```json
{
  "mcpServers": {
    "exa": {
      "command": "npx",
      "args": ["-y", "@exa/mcp-server"],
      "env": {
        "EXA_API_KEY": "${EXA_API_KEY}"
      }
    }
  }
}
```

### Using .env Files

Create `.env` in your project:

```bash
EXA_API_KEY=your-api-key
GITHUB_TOKEN=ghp_your_token
```

Load before running Claude:

```bash
source .env
claude --mcp-config exa
```

## Debugging MCP Servers

### Enable MCP Debug Mode

```bash
claude --debug mcp
```

Shows detailed MCP communication logs.

### Test MCP Server Manually

```bash
# Test with stdio
echo '{"method":"initialize"}' | npx @exa/mcp-server
```

## Common MCP Use Cases

### Use Case 1: Documentation-Augmented Development

```bash
# Load Microsoft Docs MCP
claude --mcp-config microsoft-docs

> Build an Azure Function that processes queue messages
# Claude automatically searches Microsoft docs for relevant information
```

### Use Case 2: Research-Driven Architecture

```bash
# Load Exa for web research
claude --mcp-config exa

> Research and recommend a state management solution for a large React app
# Claude searches current best practices and trends
```

### Use Case 3: Code Example Discovery

```bash
# Load Exa for code search
claude --mcp-config exa

> Find production examples of implementing rate limiting in Express
```

### Use Case 4: Multi-Source Knowledge

```bash
# Combine multiple MCP servers
claude --mcp-config exa --mcp-config microsoft-docs

> How do companies implement authentication? Show me Azure AD examples
# Uses both web search and Microsoft documentation
```

## Hands-On Exercise

Complete these MCP integration tasks:

1. **Enable Exa for web search**:
   ```bash
   claude --mcp-config exa
   > What are the latest best practices for API security in 2025?
   /exit
   ```

2. **Use Microsoft Docs**:
   ```bash
   claude --mcp-config microsoft-docs
   > Show me how to create an Azure Storage account
   /exit
   ```

3. **Configure project-level MCP**:
   ```bash
   mkdir -p ~/mcp-test/.claude
   cd ~/mcp-test
   cat > .claude/mcp.json << 'EOF'
   {
     "mcpServers": {
       "exa": {
         "command": "npx",
         "args": ["-y", "@exa/mcp-server"]
       }
     }
   }
   EOF
   claude
   > What MCP servers are configured?
   /exit
   ```

4. **Multiple MCP servers**:
   ```bash
   claude --mcp-config exa --mcp-config microsoft-docs
   > Compare AWS Lambda and Azure Functions
   /exit
   ```

5. **MCP management**:
   ```bash
   claude mcp list
   ```

## Summary

You've learned:
- ✅ What Model Context Protocol (MCP) is
- ✅ Built-in MCP servers (Exa, Perplexity, Microsoft Docs)
- ✅ How to configure MCP servers
- ✅ Using `--mcp-config` and `--strict-mcp-config`
- ✅ Project-specific MCP configuration
- ✅ Managing API keys and secrets
- ✅ Common MCP use cases
- ✅ Debugging MCP servers

## Next Steps

Continue to **[Module 08: Skills](./08-skills.md)** to learn how to create reusable AI workflows.

## Additional Resources

- [MCP Specification](https://spec.modelcontextprotocol.io/)
- [MCP Server Registry](https://github.com/modelcontextprotocol/servers)
- `claude mcp --help` for MCP commands

---

**Navigation**: [← Tools & Permissions](./06-tools-permissions.md) | [Index](./00-index.md) | [Next: Skills →](./08-skills.md)
