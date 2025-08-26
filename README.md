# LinkedIn MCP

This project provides an MCP server that exposes the LinkedIn API functionalities as tools.
It allows you to interact with the LinkedIn API using the Model Context Protocol (MCP).



```json

{
  "mcpServers": {
    "linkedin": {
      "env": {
        "LINKEDIN_ACCESS_TOKEN": "LINKEDIN_ACCESS_TOKEN"
      },
      "command": "uvx",
      "args": [
        "linkedin-mcp"
      ]
    }
  }
}
```