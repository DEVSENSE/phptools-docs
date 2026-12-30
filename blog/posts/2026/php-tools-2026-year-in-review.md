---
title: PHP Tools in 2026
description: A look back at 2026 for PHP Tools - the MCP server for AI agents, a new formatter, framework support, PHP 8.5 and 8.6, navigation, performance - and where we are heading.
date: 2026-12-31
authors:
  - jakub
tags:
  - php
  - vscode
  - visual-studio
  - MCP
  - IntelliSense
  - refactoring
  - year-in-review
categories:
  - announcement
---

# PHP Tools in 2026

In 2026 PHP Tools learned to share what the language server knows: with you in the editor, and with the AI agents working next to you.

<!-- more -->

This post is a short recap for current users and for anyone who has not looked at PHP Tools for a while. It covers what PHP Tools is and where it runs, the main features of the year, a quick reminder of what else is in the product, and the direction we are taking next.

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

## Top features of 2026

### New PHP formatter, arriving in the next update

<!-- TODO: release state -->

A new formatter engine is arriving in the next update of PHP Tools for Visual Studio Code. It aims to be faster and more predictable: it keeps code it does not need to change, and never changes the meaning of the code. It also formats HTML, JavaScript and CSS inside `.php`, Blade and Twig files, and Format Selection works for mixed HTML, PHP and Blade code.

The formatter keeps using the code styles and rules you configured. See [Code Formatting](https://docs.devsense.com/vscode/formatting/) for the current options.

### MCP server for AI agents

PHP Tools for Visual Studio Code now has a built-in MCP (Model Context Protocol) server. Compatible AI agents such as Claude can ask the language server directly for symbols and their locations, types, inheritance, references and usages, call hierarchies, framework-specific information (Laravel, WordPress, Symfony) and project structure, instead of inferring all of it from raw file contents.

Your code stays on your machine, and you choose which assistant connects. In practice this means questions like "which methods call `calculateTotal()`?" are answered by semantic analysis, not by grep.

![MCP tools](imgs/vscode-updates-2026-09/mcp-tools.png)

Read more: [Give AI Agents Deeper PHP Context with the MCP Server](mcp-server-ai-agents.md) and the [MCP documentation](https://docs.devsense.com/vscode/ai/mcp/).

### Frameworks: Laravel, Symfony, Doctrine, WordPress, Pest

Framework support grew steadily through the year:

- **Laravel**: better completion and types for models, factories and `View` without extra annotations, controller method completion, `Storage::fake` and `actingAs()` in tests, and navigation for named routes and views ([September](vscode-updates-2026-09.md), [January](vscode-updates-2026-01.md)).
- **Symfony and Doctrine**: navigation for Symfony routes defined from attributes, Doctrine magic finders, and navigation for `mappedBy` in `#[OneToMany]` relationships (VS Code changelog, 1.76.19579).
- **WordPress**: completion and references for custom actions and filters ([March](vscode-updates-2026-03.md), [June](vscode-updates-2026-06.md)).
- **Pest and PHPUnit**: completion for Pest's high-order tests, PHPUnit groups in the testing panel, and completion in `#[DataProvider()]`.

![Symbols resolved inside strings](imgs/vscode-updates-2026-03/resolve-string-symbols-1.png)

See the [Laravel](https://docs.devsense.com/vscode/frameworks/laravel/) and [WordPress](https://docs.devsense.com/vscode/frameworks/wordpress/) pages for details.

### PHP 8.5 and PHP 8.6

PHP 8.5 support arrived early in the year: the pipe operator, `clone` with property updates, and the `(void)` cast, with code actions for related refactorings. Later, PHP Tools added support for the upcoming PHP 8.6 partial function application syntax, including type inference, inlay hints and signature help.

![Partial function application in PHP Tools](imgs/php-8-6-pfa-visualstudio/sample-4.png)

Read more: [PHP 8.6 Partial Function Application](php-8-6-pfa-visualstudio.md) and [March 2026](vscode-updates-2026-03.md).

### Navigation and refactoring

- **Call hierarchy** shows incoming and outgoing calls for a method, which helps before renaming or removing it. See [Master Call Hierarchy](call-hierarchy.md).
- **Type hierarchy** lets you explore parent types and subtypes ([March 2026](vscode-updates-2026-03.md)).
- **New code actions**, among them promote constructor property, extract interface, override members, implement abstracts, and several PHP 8.5 related ones ([September](vscode-updates-2026-09.md), [January](vscode-updates-2026-01.md)).
- **Fully qualified name completion**: type `\` and the symbol is inserted as a fully qualified name instead of being auto-imported.
- **Rename refactoring** moved to the free tier in PHP Tools for Visual Studio Code, and works better across Laravel route and view names (VS Code changelog, 1.73.19211).

![Type hierarchy](imgs/vscode-updates-2026-03/typehierarchy.png)

### Performance

Code completion was reworked in August to take advantage of multi-core CPUs, so it triggers faster and uses less CPU (VS Code changelog, 1.73.19211). PHP Tools for Visual Studio received a re-implemented completion integration based on the same idea, along with improvements to type inference, diagnostics and project indexing. See [Visual Studio, September 2026](vs-updates-2026-09.md).

![Fast completion filtering in Visual Studio](https://www.devsense.com/content/updates/vs/imgs/completion-filtering.gif)

## Also in the product

A shorter list of things that are part of PHP Tools, with what changed in 2026 where something did:

- **Profiler.** Profile PHP code to see time and call counts per function, in [Visual Studio Code](https://docs.devsense.com/vscode/tools/profiling/) and [Visual Studio](https://docs.devsense.com/vs/profiling/overview/). A reminder rather than news: it is part of the product, and profiling PHPUnit tests is documented too.
- **Composer.** Browse and manage packages in [VS Code](https://docs.devsense.com/vscode/tools/composer/) and [Visual Studio](https://docs.devsense.com/vs/project/composer/). New in 2026 for Visual Studio: the Composer dependencies tree in Solution Explorer.
- **Debugging.** Function return values are shown after stepping out of a call, Xdebug settings can be overridden per workspace ([March 2026](vscode-updates-2026-03.md)), and a warning appears when a server path matches no `pathMapping` rule (VS Code changelog, 1.76.19579). See [Debugging](https://docs.devsense.com/vscode/debug/).
- **Test Explorer.** PHPUnit, ParaTest and Pest in one view, with PHPUnit group filtering added this year. See [Test Explorer](https://docs.devsense.com/vscode/test-explorer/).
- **IntelliPHP.** On-machine AI code suggestions: they run locally on the CPU, with no code sent to a server. See [Faster PHP Coding with IntelliPHP Autocomplete](intelliphp-autocomplete.md) and the [June update](vscode-updates-2026-06.md) for Starred Suggestions.

![IntelliPHP suggestions](https://docs.devsense.com/vscode/ai/imgs/intelliphp-vscode.gif)

## Looking ahead

The MCP server and call hierarchy point in one direction: the language server as the shared source of truth for both developers and AI agents. We want to keep working on deeper code analysis, and on editor features that work together with AI agents and with you, built on the same understanding of your project. These are directions we are exploring, not a schedule.

## Thank you

Thank you to everyone who reported issues, shared feedback and tested early builds this year.

- [Download PHP Tools](https://www.devsense.com/en/download)
- [Documentation](https://docs.devsense.com/)
- [Community forum](https://community.devsense.com/)
