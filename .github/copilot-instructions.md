# Copilot Instructions for MCP Login Server

<!-- Use this file to provide workspace-specific custom instructions to Copilot. For more details, visit https://code.visualstudio.com/docs/copilot/copilot-customization#_use-a-githubcopilotinstructionsmd-file -->

You can find more info and examples at https://modelcontextprotocol.io/llms-full.txt

## Project Overview

This is a Model Context Protocol (MCP) server that provides login functionality for http://localhost with specific credentials. The server is built with TypeScript and uses the MCP SDK to provide tools that can interact with the Playwright MCP server for browser automation.

## Key Components

- **Login Tool**: Provides automated login functionality using predefined credentials
- **Playwright Integration**: Connects to the existing Playwright MCP server for browser control
- **MCP SDK**: Uses the official Model Context Protocol SDK for server implementation

## Development Guidelines

- Follow TypeScript best practices
- Use proper error handling for browser automation
- Implement proper tool validation using Zod schemas
- Ensure compatibility with the MCP protocol specification
- Use the existing Playwright MCP server tools for browser interactions

## Credentials

- Username: admin
- Password: AIWorkshopJuly!25
- Target URL: http://localhost
