---
title: PHP Tools in 2026
description: An overview of PHP Tools, where it runs and what each part does, with what was new in 2026 - including the new formatter and the MCP server for AI agents.
date: 2026-12-31
authors:
  - jakub
tags:
  - php
  - vscode
  - vs
  - MCP
  - IntelliSense
  - refactoring
categories:
  - announcement
---

# PHP Tools in 2026

In 2026 PHP Tools learned to share what the language server knows: with you in the editor, and with the AI agents working next to you.

This post is an overview of PHP Tools: what it is, where it runs and what each part of it does, with what was new in 2026 marked in each part.

<!-- more -->

## What PHP Tools is, and where it runs

PHP Tools is one PHP language server with one understanding of your code: types, symbols, references, framework conventions and project structure. The editor integrations are built on top of it, so the same analysis is available in the environment you already use:

- [PHP Tools for Visual Studio](https://docs.devsense.com/vs/)
- [PHP Tools for Visual Studio Code](https://docs.devsense.com/vscode/), including VS Code compatible editors such as Cursor, VSCodium and [Google Antigravity](https://docs.devsense.com/other/antigravity/)
- [Zed](https://docs.devsense.com/other/zed/)
- [Neovim](https://docs.devsense.com/other/neovim/) and [Sublime Text](https://docs.devsense.com/other/sublime/)
- Any editor that supports the Language Server Protocol, through the [standalone language server](https://docs.devsense.com/other/lsp/)
- AI agents, through the [MCP server](https://docs.devsense.com/other/mcp/)
- The command line, with the [`phpy` analysis tool](https://docs.devsense.com/other/phpy/)

The [downloads page](https://www.devsense.com/en/download) has the installers for Visual Studio and Visual Studio Code.

## New in 2026 at a glance

- A [new PHP formatter](#code-formatting) for Visual Studio Code.
- An [MCP server](#mcp-server-for-ai-agents) that gives AI agents the language server's knowledge of your code.
- [Code completion](#code-completion-and-navigation) reworked to use multi-core CPUs.
- [Rename refactoring](#code-completion-and-navigation) in the free tier of Visual Studio Code, and type hierarchy.
- Growing [framework support](#frameworks): Laravel, Symfony, Doctrine, WordPress and Pest.
- A [Composer dependencies tree](#composer) in Visual Studio.

## The product, part by part

### In the editor

#### Code completion and navigation

Completion and navigation are built on a type-aware analysis of your whole workspace.

- Context-aware completion with inferred types, improved by PHPDoc annotations.
- Go to definition, find references and rename.
- Call hierarchy: incoming and outgoing calls for a method ([guide](call-hierarchy.md)).
- Type hierarchy: parent types and subtypes.

**New in 2026:** completion was [reworked in August](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) to use multi-core CPUs, and Visual Studio got a re-implemented completion integration ([September](vs-updates-2026-09.md)). Type hierarchy arrived in [March](vscode-updates-2026-03.md), and rename moved to the free tier in Visual Studio Code.

![Type hierarchy](imgs/vscode-updates-2026-03/typehierarchy.png)

Docs: [Code Completion](https://docs.devsense.com/vscode/editor/completion/), [Navigation](https://docs.devsense.com/vscode/editor/navigation/)

#### Code actions and diagnostics

The editor reports problems as you type and offers quick fixes and refactorings under the light bulb or with <kbd>Ctrl+.</kbd>.

- Analysis runs incrementally in the background, so only changed code is re-analyzed.
- Quick fixes are also available in the Problems view, next to each problem.
- Refactorings that simplify code, such as replacing `array()` with the short syntax or turning a `switch` into a `match`.
- Severity and auto-fix on save can be configured in `.editorconfig`.

**New in 2026:** code actions for modern syntax in the [January update](vscode-updates-2026-01.md), such as array spread and callable syntax, and for object-oriented code in the [September update](vscode-updates-2026-09.md): Promote Constructor Property, Extract Interface, Override Members and Implement Abstracts.

![Array spread code action](imgs/vscode-updates-2026-01/code-action-array-spread.gif)

Docs: [Code Actions](https://docs.devsense.com/vscode/code%20actions/overview/), [list of code actions](https://docs.devsense.com/vscode/code%20actions/list/), [Problems](https://docs.devsense.com/vscode/problems/)

#### Code formatting

The integrated formatter keeps PHP code in the code style your team uses.

- Format Document, Format Selection and format on type.
- Code styles such as PSR-12, PSR-2, Allman, K&R, Laravel and WordPress.
- Formatting rules that override the selected code style.
- HTML, JavaScript and CSS inside `.php`, Blade and Twig files.

**New in 2026:** a new formatter engine for Visual Studio Code. It is more predictable: it changes only what it needs to, and never changes what the code does. New settings control keyword, type keyword, magic constant and cast casing, short cast names, spaces within cast parentheses and spaces around type operators ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

![Format Document](https://docs.devsense.com/vscode/imgs/format-document.gif)

Docs: [Code Formatting](https://docs.devsense.com/vscode/formatting/)

#### Frameworks

PHP Tools understands framework conventions, so completion, types and navigation work without extra annotations.

- **Laravel:** models, factories, `View`, controller methods, and named routes and views.
- **Symfony and Doctrine:** routes, services, translation ids, Twig template parameters, service parameter names, route parameters, and Doctrine magic finders.
- **WordPress:** completion and references for custom actions and filters.

**New in 2026:** better Laravel types and navigation ([January](vscode-updates-2026-01.md), [September](vscode-updates-2026-09.md)), WordPress custom hooks ([March](vscode-updates-2026-03.md), [June](vscode-updates-2026-06.md)), and Symfony and Doctrine navigation and completion ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

![Symbols resolved inside strings](imgs/vscode-updates-2026-03/resolve-string-symbols-1.png)

Docs: [Laravel](https://docs.devsense.com/vscode/frameworks/laravel/), [WordPress](https://docs.devsense.com/vscode/frameworks/wordpress/)

### Run, debug and test

#### Debugging

Debug PHP with Xdebug from the editor: inspect variables, stack traces and exceptions, and step through the code.

- Breakpoints: conditional, on hit count, and logging to the Debug console.
- Stepping by line, in and out; watch tooltips, locals and superglobals.
- Break on exceptions, warnings and errors.
- Debug launch profiles and a built-in web server.

**New in 2026:** function return values are shown after stepping out of a call, Xdebug settings can be overridden per workspace ([March](vscode-updates-2026-03.md)), and a [warning appears when a server path matches no `pathMapping` rule](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog).

![PHP debugging in Visual Studio Code](https://docs.devsense.com/vscode/debug/img/vscode-xdebug.png)

Docs: [Debugging in Visual Studio Code](https://docs.devsense.com/vscode/debug/), [Debugging in Visual Studio](https://docs.devsense.com/vs/debugging/breakpoints/)

#### Testing

Test Explorer runs and shows your PHPUnit, ParaTest and Pest tests next to the code.

- One view with the status of every test, and test icons right in the code.
- Run one or more tests, or debug them with Xdebug.
- Profile tests and collect code coverage.
- The test list updates automatically when the test files change.

**New in 2026:** PHPUnit group filtering in the testing panel, completion for Pest's high-order tests, and completion in `#[DataProvider()]` ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

![Test Explorer](https://docs.devsense.com/vscode/imgs/test-explorer.gif)

Docs: [Test Explorer in Visual Studio Code](https://docs.devsense.com/vscode/test-explorer/), [Test Explorer in Visual Studio](https://docs.devsense.com/vs/testing/test-explorer/)

#### Profiler

The profiler shows how much time was spent in each function and how many calls were made to it. It works with Xdebug and reads cachegrind output, which helps you find slow and resource-consuming functions and classes.

- Call times: calls, self time and total time per function.
- Callers and callees of a function, with times.
- Hot paths highlighted in the source code in Visual Studio Code.
- Profiling of PHPUnit tests from Test Explorer.

![Profiler call times](https://docs.devsense.com/vscode/tools/imgs/profile-calltimes.png)

Docs: [Profiler in Visual Studio Code](https://docs.devsense.com/vscode/tools/profiling/), [Profiler in Visual Studio](https://docs.devsense.com/vs/profiling/overview/)

#### Composer

Composer is built in, so you manage packages without leaving the editor.

- Visual Studio Code: `composer.json` completion for package names and versions from packagist.org, with tooltips and installed versions.
- Visual Studio Code: `update` and `remove` code actions, and abandoned packages in the Problems view.
- Visual Studio: install packages from packagist.org in a dialog and manage them in Solution Explorer.

**New in 2026:** the Composer dependencies tree in Solution Explorer in Visual Studio.

![Composer dependencies tree in Visual Studio](https://www.devsense.com/content/updates/vs/imgs/composer-tree.png)

Docs: [Composer in Visual Studio Code](https://docs.devsense.com/vscode/tools/composer/), [Composer in Visual Studio](https://docs.devsense.com/vs/project/composer/)

### AI

#### MCP server for AI agents

The built-in MCP (Model Context Protocol) server in PHP Tools for Visual Studio Code lets AI agents ask the language server instead of inferring everything from raw files.

- Symbols and their locations, types, inheritance, references and usages.
- Call hierarchies and project structure.
- Framework-specific information for Laravel, WordPress and Symfony.
- Your code stays on your machine, and you choose which agent connects, including [OpenAI Codex](https://docs.devsense.com/other/mcp/codex/) and Claude Code.

**New in 2026:** the whole MCP server. See [Give AI Agents Deeper PHP Context with the MCP Server](mcp-server-ai-agents.md).

![MCP tools](imgs/vscode-updates-2026-09/mcp-tools.png)

Docs: [MCP server for Visual Studio Code](https://docs.devsense.com/vscode/ai/mcp/), [MCP documentation](https://docs.devsense.com/other/mcp/)

#### IntelliPHP

IntelliPHP suggests PHP code as you type, from short completions to whole lines.

- Runs locally on your machine, on the CPU.
- No code is sent to a server.
- Trained specifically on PHP code, for context-aware suggestions.
- Its main aim is to save time spent typing; you can disable or uninstall it at any time.

**New in 2026:** Starred Suggestions, which re-rank the completion list with star icons ([June update](vscode-updates-2026-06.md)).

![IntelliPHP suggestions](https://docs.devsense.com/vscode/ai/imgs/intelliphp-vscode.gif)

Docs: [IntelliPHP](https://docs.devsense.com/vscode/ai/intelliphp/), [Faster PHP Coding with IntelliPHP Autocomplete](intelliphp-autocomplete.md)

## Also new in 2026

- **PHP 8.5 and 8.6 language support:** pipe operator (`|>`) checks and code actions that simplify pipe expressions ([January](vscode-updates-2026-01.md)), the `clone` with syntax and the `(void)` cast ([March](vscode-updates-2026-03.md)), and PHP 8.6 partial function application ([PFA post](php-8-6-pfa-visualstudio.md)).

## Looking ahead

The MCP server and call hierarchy point in one direction: the language server as the shared source of truth for both developers and AI agents. We want to keep working on deeper code analysis, and on editor features that work together with AI agents and with you, built on the same understanding of your project. These are directions we are exploring, not a schedule.

## Thank you

Thank you to everyone who reported issues, shared feedback and tested early builds this year.

- [Download PHP Tools](https://www.devsense.com/en/download)
- [Documentation](https://docs.devsense.com/)
- [VS Code changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) and [Visual Studio release notes](https://www.devsense.com/en/updates/vs/v1-91)
- [Community forum](https://community.devsense.com/)
