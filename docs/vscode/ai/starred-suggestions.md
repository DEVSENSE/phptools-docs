/*
Title: Starred Suggestions
Description: Local AI Completion Suggestions
*/

# Starred Suggestions

> This feature is available for **PREMIUM** users.

When completing object or class members (after typing `->`, `?->`, or `::`), the editor uses an extremely fast, fully local machine AI model to predict the most relevant methods, properties, or constants for the current context.

The top 5 most probable members are automatically sorted to the very top of the completion list and marked with a star icon (★) next to their name.

![IntelliPHP helping with Laravel snippet](imgs/starred-completion.png)

Because the prediction model runs entirely on your local machine, there is zero network latency, and your code never leaves your computer.

## Availability

Starred Suggestions is available in [PHP Tools for Visual Studio Code](../index.md) and in the other editors that use the PHP Tools language server with a license key: [Zed](../../other/zed/index.md), [Neovim](../../other/neovim/index.md) and [Sublime Text](../../other/sublime/index.md).

## Settings

This behavior is enabled by default and can be disabled using the following setting:

```json
"php.completion.starredSuggestions": false
```