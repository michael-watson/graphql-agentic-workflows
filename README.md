# GraphQL Agentic Workflows

This repository contains `AGENTS.md` files for agentic workflows with GraphQL that have been presented by `michael-watson`. 

- **AGENTS-openapi.md**: This file can be used to create the persona of a "Apollo Connectors Architect" that can generate a GraphQL API from any OpenAPI specification.
  - *Example prompt: Can you connect all the endpoints in the ./openapi.json file?*
- **AGENTS-tools.md**: This file can be used to create the persona of a "MCP Tool Architect" that is focused on building a tool based on the graph you have. You can also pair an OpenAPI spec file with this persona to generate a graph based on your desired tool shape.
  - *Example prompt: Can you connect together the endpoints in the api.oas.yaml file to create this tool operation shape?*
  - *Example prompt: Can you connect together the endpoints in the api.oas.yaml file to create this tool operation shape?*

## Instructions

Copy the desired markdown file into your root folder and rename it to `AGENTS.md` to be used with your agent. If you are using Claude, you will need to rename the file to `CLAUDE.md` to be picked up in your sessions. 