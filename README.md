# Symboulos plugin

Connects your assistant to your own Symboulos account (https://app.symboulos.ai) so you can red-team a decision before you commit to it, and look back at what you decided and why.

## Where to get it

- **Claude:** this plugin is published from https://github.com/chrizbo/symboulos-plugin. The Symboulos connector is also listed in Claude's directory.
- **ChatGPT and Codex:** [install Symboulos from OpenAI's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b18537fffbc8191aae3ab09d139da3f).

## What it does

- **Red-team this plan:** asks where you stand, then runs a Symboulos analysis and shows the verdict, the most fragile assumptions and the biggest risks. You can ask follow-up questions about the result.
- **What did we decide:** searches your saved decisions and reads the report, so you can see what you decided, why, and what has changed.

## Connecting and data

The plugin has no backend of its own. It connects to the Symboulos MCP server at https://app.symboulos.ai/mcp and you sign in to your Symboulos account in the browser when it first connects. It can read your decisions and reports, and, with the analyze permission, start analyses and ask follow-ups, which use your Symboulos allowance. You can disconnect any connected app in Symboulos under Account settings > Connected apps. Your assistant's own material is sent to Symboulos only when you ask for an analysis.

Privacy policy: https://app.symboulos.ai/privacy.html
Terms: https://app.symboulos.ai/terms.html
Support: info@symboulos.ai
