---
title: PHP Tools in 2026
description: A look back at 2026 for PHP Tools - the MCP server for AI agents, a new formatter, code actions, framework support, navigation, performance, the profiler and Composer - and where we are heading.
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

<!-- more -->

This post is a short recap for current users and for anyone who has not looked at PHP Tools for a while. It covers what PHP Tools is and where it runs, the highlights of the product with what was new this year, a quick reminder of what else is in it, and the direction we are taking next.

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

## The highlights

What PHP Tools gives you, with what was new in 2026 marked in each section.

### New PHP formatter

A new formatter engine is now available in PHP Tools for Visual Studio Code. It is more predictable: it changes only what it needs to, and never changes what the code does. The language server now also formats the HTML, JavaScript and CSS in `.php`, Blade and Twig files, using your existing VS Code HTML format settings, and Format Selection works in files that mix HTML, PHP and Blade.

New settings under `php.format.rules.` cover casing and casts. They sit next to the existing `php.format.codeStyle` and `php.format.rules.*` settings:

- `keywordCasing`: casing of keywords (`keep`, `lowercase` or `uppercase`).
- `typeKeywordCasing`: casing of type keywords such as `int` or `string`.
- `magicConstantCasing`: casing of magic constants such as `__DIR__`.
- `castCasing`: casing of casts.
- `shortCastNames`: use the short cast names, for example `(int)` instead of `(integer)`.
- `spaceWithinCastParens`: spaces inside cast parentheses, as in `( int )`.
- `spaceAroundTypeOperators`: spaces around `|` and `&` in union, intersection and DNF types (`keep`, `none` or `single`).

![Format Document](https://docs.devsense.com/vscode/imgs/format-document.gif)

See [Code Formatting](https://docs.devsense.com/vscode/formatting/) for the current options and the [changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) for the full list.

### MCP server for AI agents

*New in 2026.* PHP Tools for Visual Studio Code now has a built-in MCP (Model Context Protocol) server. Compatible AI agents can ask the language server directly for symbols and their locations, types, inheritance, references and usages, call hierarchies, framework-specific information (Laravel, WordPress, Symfony) and project structure, instead of inferring all of it from raw file contents. You can use it from OpenAI Codex (see [Codex IDE/CLI](https://docs.devsense.com/other/mcp/codex/)) and from Claude Code, as with any MCP-capable agent; the [MCP documentation](https://docs.devsense.com/other/mcp/) covers the server in general.

Your code stays on your machine, and you choose which assistant connects. In practice this means questions like "which methods call `calculateTotal()`?" are answered by semantic analysis, not by grep.

![MCP tools](imgs/vscode-updates-2026-09/mcp-tools.png)

Read more: [Give AI Agents Deeper PHP Context with the MCP Server](mcp-server-ai-agents.md) and the [MCP documentation for VS Code](https://docs.devsense.com/vscode/ai/mcp/).

### Code actions

Code actions are quick refactorings and fixes that appear next to the code, under the light bulb or with <kbd>Ctrl+.</kbd>. Many of them do not fix a problem, they simplify the code: for example replacing `array()` with the short array syntax, adding or removing `use` statements, or turning a `switch` into a `match`. You stay in control of how they behave:

- Optionally apply them automatically on save: mark an action as `autofix` in `.editorconfig` and enable `"editor.codeActionsOnSave": { "source.fixAll": "explicit" }` (see [Auto-Fix](https://docs.devsense.com/vscode/code%20actions/autofix/)).
- Change how an action is shown with `.editorconfig`: as a hint (the default), a message, a warning or an error, or hide it (see [Code Action Severity](https://docs.devsense.com/vscode/code%20actions/severity/)).

A few examples from the [January update](vscode-updates-2026-01.md), which added code actions for modern syntax:

**Clone with.** Replace `clone` with the new `clone with` syntax.

![clone with action](imgs/vscode-updates-2026-01/code-action-clone-with.gif)

**Array spread.** Replace `array_merge()` with the array spread syntax.

![array spread action](imgs/vscode-updates-2026-01/code-action-array-spread.gif)

**Callable syntax.** Turn an anonymous function into the new callable syntax.

![callable syntax action](imgs/vscode-updates-2026-01/code-action-callable-syntax.gif)

The [September update](vscode-updates-2026-09.md) covers code actions for object-oriented code: Promote Constructor Property, Extract Interface, Override Members and Implement Abstracts. Extract Interface creates a new interface in a new file from the public members of the current class.

![Extract interface](https://docs.devsense.com/vscode/editor/imgs/extract-interface-codeaction.png)

See the full [list of code actions](https://docs.devsense.com/vscode/code%20actions/list/) and the [code actions overview](https://docs.devsense.com/vscode/code%20actions/overview/).

### Navigation and rename

- **Call hierarchy** shows incoming and outgoing calls for a method, which helps before renaming or removing it. See [Master Call Hierarchy](call-hierarchy.md).
- **Type hierarchy** lets you explore parent types and subtypes ([March 2026](vscode-updates-2026-03.md)).
- **Fully qualified name completion**: type `\` and the symbol is inserted as a fully qualified name instead of being auto-imported.
- **Rename refactoring** moved to the free tier in PHP Tools for Visual Studio Code in 2026, and works better across [Laravel route and view names](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog).

![Type hierarchy](imgs/vscode-updates-2026-03/typehierarchy.png)

### Frameworks: Laravel, Symfony, Doctrine, WordPress, Pest

Framework support grew steadily through the year:

- **Laravel**: better completion and types for models, factories and `View` without extra annotations, controller method completion, `Storage::fake` and `actingAs()` in tests, and navigation for named routes and views ([September](vscode-updates-2026-09.md), [January](vscode-updates-2026-01.md)).
- **Symfony and Doctrine**: navigation for Symfony routes defined from attributes, Doctrine magic finders, and `mappedBy` in `#[OneToMany]` relationships ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)), plus completion and navigation for Symfony services and translation ids, Twig template parameters, and completion of service parameter names and route parameters.
- **WordPress**: completion and references for custom actions and filters ([March](vscode-updates-2026-03.md), [June](vscode-updates-2026-06.md)).
- **Pest and PHPUnit**: completion for Pest's high-order tests, PHPUnit groups in the testing panel, and completion in `#[DataProvider()]`.

![Symbols resolved inside strings](imgs/vscode-updates-2026-03/resolve-string-symbols-1.png)

See the [Laravel](https://docs.devsense.com/vscode/frameworks/laravel/) and [WordPress](https://docs.devsense.com/vscode/frameworks/wordpress/) pages for details.

### Performance

*New in 2026.* Code completion was reworked in August to take advantage of [multi-core CPUs](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog), so it triggers faster and uses less CPU. PHP Tools for Visual Studio received a re-implemented completion integration based on the same idea, along with improvements to type inference, diagnostics and project indexing. See [Visual Studio, September 2026](vs-updates-2026-09.md).

![Fast completion filtering in Visual Studio](https://www.devsense.com/content/updates/vs/imgs/completion-filtering.gif)

### Profiler

The profiler shows how much time was spent in each function and how many calls were made to it. It works with Xdebug and reads cachegrind output.

- **Start:** in VS Code, add `"profile": true` to a `launch.json` configuration, run it and make a request; a `cachegrind.out.*.gz` file is written. In Visual Studio, open the PHP Profiling tool window from the Debug menu, click Start Profiling and open your site in the browser.
- **Call times:** the functions view lists calls, self time and total time per function.
- **Callers and callees:** the function details view shows who calls a function and what it calls, with times.
- **Hot paths:** in VS Code, hot paths of a loaded profile are highlighted in the source code.
- **Tests:** profile PHPUnit tests from Test Explorer.

See the docs for [Visual Studio Code](https://docs.devsense.com/vscode/tools/profiling/) and [Visual Studio](https://docs.devsense.com/vs/profiling/overview/).

![Profiler call times](https://docs.devsense.com/vscode/tools/imgs/profile-calltimes.png)

### Composer

Composer is built in, so you manage packages without leaving the editor.

- **VS Code:** the `composer.json` editor completes package names and versions from packagist.org, shows tooltips and the installed version next to each requirement, offers `update` and `remove` code actions and a CodeLens to run scripts. Abandoned packages are reported in the Problems view. Commands such as `composer: install`, `update` and `require` run as VS Code tasks. See [Composer in VS Code](https://docs.devsense.com/vscode/tools/composer/).
- **Visual Studio:** browse and install packages from packagist.org in a dialog, manage installed packages in Solution Explorer, and see Composer output in the Output pane. See [Composer in Visual Studio](https://docs.devsense.com/vs/project/composer/).
- **New in 2026 for Visual Studio:** the Composer dependencies tree in Solution Explorer.

![Composer dependencies tree in Visual Studio](https://www.devsense.com/content/updates/vs/imgs/composer-tree.png)

## PHP 8.5 and 8.6 support

PHP Tools follows the language as it evolves. This year that meant:

- **The `|>` pipe operator** (PHP 8.5): type inference, validation that arguments are valid callables, compatibility checks and code actions for simplifying pipe expressions ([January 2026](vscode-updates-2026-01.md)).
- **`clone` with property updates** (PHP 8.5): the new `clone` function syntax is understood by code intelligence, and a code action converts `clone` to `clone with` (shown under Code actions above; [March 2026](vscode-updates-2026-03.md)).
- **The `(void)` cast**: parsing, formatting and diagnostics ([March 2026](vscode-updates-2026-03.md)).
- **PHP 8.6 partial function application**, ahead of the release, with type inference, inlay hints and signature help ([PHP 8.6 Partial Function Application](php-8-6-pfa-visualstudio.md)).

![Pipe operator](imgs/vscode-updates-2026-01/pipe-operator.png)

![clone with](imgs/vscode-updates-2026-03/clone-with.png)

![Partial function application in PHP Tools](imgs/php-8-6-pfa-visualstudio/sample-4.png)

## Also in the product

A shorter list of other things that are part of PHP Tools, with what changed in 2026 where something did:

- **Debugging.** Function return values are shown after stepping out of a call, Xdebug settings can be overridden per workspace ([March 2026](vscode-updates-2026-03.md)), and a [warning appears when a server path matches no `pathMapping` rule](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog). See [Debugging](https://docs.devsense.com/vscode/debug/).
- **Test Explorer.** PHPUnit, ParaTest and Pest in one view, with PHPUnit group filtering added this year. See [Test Explorer](https://docs.devsense.com/vscode/test-explorer/).
- **IntelliPHP.** On-machine AI code suggestions: they run locally on the CPU, with no code sent to a server. See [Faster PHP Coding with IntelliPHP Autocomplete](intelliphp-autocomplete.md) and the [June update](vscode-updates-2026-06.md) for Starred Suggestions.

![IntelliPHP suggestions](https://docs.devsense.com/vscode/ai/imgs/intelliphp-vscode.gif)

## Looking ahead

The MCP server and call hierarchy point in one direction: the language server as the shared source of truth for both developers and AI agents. We want to keep working on deeper code analysis, and on editor features that work together with AI agents and with you, built on the same understanding of your project. These are directions we are exploring, not a schedule.

## Thank you

Thank you to everyone who reported issues, shared feedback and tested early builds this year.

- [Download PHP Tools](https://www.devsense.com/en/download)
- [Documentation](https://docs.devsense.com/)
- [VS Code changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) and [Visual Studio release notes](https://www.devsense.com/en/updates/vs/v1-91)
- [Community forum](https://community.devsense.com/)
