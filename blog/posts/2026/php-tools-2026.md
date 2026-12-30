---
title: "The PHP IDE in Your Editor, and in Your AI Agent: PHP Tools in 2026"
description: PHP Tools by DEVSENSE brings IntelliSense, code analysis, refactoring, formatting, debugging, testing, profiling, Composer and an MCP server for AI agents to Visual Studio, Visual Studio Code and other editors.
date: 2026-12-30
authors:
  - jakub
tags:
  - php
  - vscode
  - visual studio
  - IntelliSense
  - MCP
  - formatter
  - debugging
categories:
  - product
---

# The PHP IDE in Your Editor, and in Your AI Agent: PHP Tools in 2026

Your AI agent can read every file in your PHP project, but it has to guess which `PaymentGateway::charge()` a call actually resolves to. You want more than a guess from your own tools too: a debugger, a profiler, Composer and a formatter that matches your team's style, in the editor you already use, without switching IDEs or learning a new one.

PHP Tools by DEVSENSE is that toolset: IntelliSense, code analysis, refactoring, formatting, debugging, testing, profiling and Composer, in Visual Studio, Visual Studio Code and any editor that speaks LSP. In 2026 your AI agent got the same language server through MCP, so it can ask instead of guess. A new formatter changes only what it needs to. And code completion got faster on multi-core CPUs.

<!-- more -->

## One engine, every editor

PHP Tools is built on a shared language-server architecture, so the same core PHP analysis serves each editor ([PHP 8.6 post](php-8-6-pfa-visualstudio.md)). Features differ by editor; the sections below say which is which.

- **Visual Studio.** [PHP Tools for Visual Studio](https://docs.devsense.com/vs/), including the Community edition.
- **VS Code and forks.** [PHP Tools for Visual Studio Code](https://docs.devsense.com/vscode/) also runs in Cursor, VSCodium and Google Antigravity, and in the browser on vscode.dev and github.dev with some limits.
- **Zed, Neovim, Sublime Text.** Each has a [documented setup](https://docs.devsense.com/other/); Premium features need a license key there.
- **Any LSP editor and the command line.** `devsense-php-ls` is the standalone language server on npm. `phpy` analyzes and formats PHP files from a terminal.
- **AI agents.** The MCP server is built into the VS Code extension and into `devsense-php-ls`.

Since November, the VS Code interface also speaks Czech, German, Spanish, Japanese and Chinese. Some features are free, such as the code style presets and, in VS Code, rename. Others, such as whole-workspace analysis, Starred Suggestions and the customizable formatter, are Premium, and a free 30-day trial unlocks all Premium features in both Visual Studio and VS Code.

## Write and understand code

### IntelliSense

Type `$request->` and the list shows what that variable can be, not everything in the workspace. The editor analyses the whole workspace and infers types as you type.

![Signature help with parameter documentation while typing a getBool() call, over PHP code in VS Code](https://docs.devsense.com/vscode/imgs/completion-tooltip.gif)

- **Type inference.** Expression, return, property and local variable types are inferred, so completion is scope-aware and type-aware.
- **Informative list.** Entries show namespace, parameters and deprecation. Trigger again for full details.
- **Signature help.** Typing `(` or `,` lists overloads and highlights the current parameter, also for constructors.
- **Annotations understood.** PHPDoc generics and conditional types, most PHPStan and Psalm annotations, `@mixin` and `.phpstorm.meta.php`.
- **Tooltips, hints, imports.** Tooltips show the inferred type and PHPDoc, and link built-in functions to the PHP manual. Inlay hints name parameters in both editors, and auto-import adds the `use` for you.

**New in 2026:** Starred Suggestions put the most likely members first ([VS Code](vscode-updates-2026-06.md), [Visual Studio](https://www.devsense.com/en/updates/vs/v1-89)). In both editors, typing `\` lists everything under a namespace and inserts the fully qualified name, and completion is faster on multi-core CPUs ([VS Code](vscode-updates-2026-09.md), [Visual Studio](https://www.devsense.com/en/updates/vs/v1-90)). VS Code also got 100+ generics and Laravel improvements ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

Learn more: [completion](https://docs.devsense.com/vscode/editor/completion), [tooltips](https://docs.devsense.com/vscode/editor/tooltips), [PHPDoc](https://docs.devsense.com/vscode/editor/phpdoc)

### Code analysis

A wrong argument type, a missing mandatory argument, a return value that does not match: you see each one as you type, not at runtime.

![The VS Code Problems window listing PHP diagnostics, such as PHP0413 unknown class and PHP0433 case label already handled, in a WordPress project](https://docs.devsense.com/vscode/imgs/problems-window.png)

- **Continuous analysis.** The editor indexes everything in the workspace, infers types and re-runs diagnostics incrementally.
- **Type and structure checks.** Argument type mismatches, missing mandatory arguments and return value mismatches come with diagnostic codes.
- **PHP version validation.** Constructs your project's PHP version does not have are reported as errors (documented for Visual Studio).
- **Whole workspace.** Opened files are analysed by default. Premium extends analysis to the entire workspace, without `vendor` (VS Code).
- **Your rules.** Suppress a diagnostic or change its severity through `.editorconfig`, settings or PHPDoc tags (VS Code).

**New in 2026:** VS Code dims unused class methods, constants and properties and flags conditions that are always `false` ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Both editors validate parameters of closures and indirect calls ([VS Code](vscode-updates-2026-03.md), [Visual Studio](https://www.devsense.com/en/updates/vs/v1-89)). Visual Studio highlights whole unreachable blocks ([October](https://www.devsense.com/en/updates/vs/v1-91)).

Learn more: [Problems in VS Code](https://docs.devsense.com/vscode/problems/), [code validation in Visual Studio](https://docs.devsense.com/vs/code%20validation/code-validation), [diagnostic codes](https://docs.devsense.com/vs/code%20validation/diagnostics)

### Navigation

You open an unfamiliar class and need to know who uses it and what extends it. Jump to the definition, list every reference, and open the hierarchy.

![Find All References for site_id in a WordPress project: a peek view with 21 references grouped by file](https://docs.devsense.com/vscode/imgs/find-all-refs.gif)

- **Go to.** Go to Definition, Go to Symbol, Go to Implementation and Open Symbol by Name (VS Code). Visual Studio adds Navigate To, Class View and the Navigation Bar.
- **Find all references.** Available in both editors.
- **CodeLens.** Above classes, functions, properties and constants: references, implementations, overrides and trait uses, in both editors.
- **Hierarchies.** Call hierarchy, incoming and outgoing, and type hierarchy for classes, interfaces and traits, from the context menu (VS Code).
- **Into packages.** Browse and navigate inside Composer packages and PHAR archives, with IntelliSense (Visual Studio).

**New in 2026:** Call hierarchy ([September](vscode-updates-2026-09.md)) and type hierarchy ([March](vscode-updates-2026-03.md)) are new in VS Code. References and navigation now reach string literals, such as WordPress hook names ([June](vscode-updates-2026-06.md)). In Visual Studio, Ctrl+Click on `"show"` goes to the method it names ([April](https://www.devsense.com/en/updates/vs/v1-89)).

Learn more: [navigation](https://docs.devsense.com/vscode/editor/navigation), [CodeLens](https://docs.devsense.com/vscode/editor/code-lens), [type hierarchy](https://docs.devsense.com/vscode/tools/type-hierarchy)

### Refactoring and code actions

Press `Ctrl+.` on a symbol and pick the fix: add the missing `use`, implement the abstract methods, extract a block into a function.

![Extracting a block of code into a new function in VS Code, with the rename prompt for the new function name myfunction](https://docs.devsense.com/vscode/imgs/extract-function.gif)

- **Rename.** Rename Symbol across the project, with Rename with Preview in Visual Studio. It takes PHPDoc and dynamic constructs into account.
- **Extract (VS Code).** Extract function, constant or interface, with a preview.
- **Generate.** Getters and setters, PHPDoc blocks, missing abstract methods and properties, overrides and promoted constructor properties.
- **Imports.** Add the `use`, fully qualify the name, or add a short name for unknown types. Organize uses removes and sorts them, also on save.
- **Quick fixes.** VS Code documents 32 more actions, such as short array syntax, null coalescing and the null-safe operator. Mark any action as auto-fix to apply it on save.

**New in 2026:** Rename moved to the free tier without limits in VS Code ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Promote a field to a constructor property is new in VS Code ([September](vscode-updates-2026-09.md)) and in Visual Studio ([October](https://www.devsense.com/en/updates/vs/v1-91)). Both editors can simplify spread operators ([January](vscode-updates-2026-01.md), [Visual Studio April](https://www.devsense.com/en/updates/vs/v1-89)).

Learn more: [code actions](https://docs.devsense.com/vscode/code%20actions/overview), [all actions](https://docs.devsense.com/vscode/code%20actions/list), [suggestions in Visual Studio](https://docs.devsense.com/vs/editor/suggestions)

### Code formatting

Pick PSR-12, Laravel, WordPress or Drupal, press `Shift+Alt+F`, and the file matches your team's style.

![Format Document on a fibb() function in VS Code: before, uneven spacing; after, normalized spacing and braces](https://docs.devsense.com/vscode/imgs/format-document.gif)

- **Code styles.** PSR-12 (the default), PSR-2, PER, Allman, K&R, Laravel, WordPress, Drupal and Joomla. The presets are free.
- **Format when you want.** Format Document, Format Selection, on type, on save and on paste (VS Code).
- **.editorconfig first.** The `.editorconfig` file is read and has priority over editor settings (VS Code).
- **Per-rule control.** Customize individual rules (Premium).
- **Mixed files.** Visual Studio formats HTML and PHP mixed in one file.

**New in 2026:** The new formatter engine changes only what it needs and never changes behaviour. It formats HTML, JavaScript and CSS in PHP, Blade and Twig files, supports Format Selection in mixed files and `@formatter:off`, and adds seven settings for keyword, type keyword, magic constant and cast casing, short cast names, spacing inside cast parentheses and spacing around type operators (VS Code, [changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Visual Studio reads `.editorconfig` and IntelliJ IDEA formatting directives ([August](https://www.devsense.com/en/updates/vs/v1-90)).

Learn more: [formatting](https://docs.devsense.com/vscode/formatting/), [code styles](https://docs.devsense.com/vscode/formatting/code-styles), [.editorconfig](https://docs.devsense.com/vscode/editor/editorconfig)

### Templates and web languages

Your templates get the same IntelliSense as your PHP: Blade directives, Twig filters, and HTML, CSS and JavaScript inside `.php` files. You stop switching between plain-text views and the code that feeds them.

![Twig filter completion in Visual Studio: typing upp after a string offers upper, with the tooltip Converts a string to uppercase](https://docs.devsense.com/vs/editor/imgs/twig-completion.png)

- **Blade.** Directive, component and view completion with navigation in VS Code, including Livewire actions. Highlighting, tooltips, completion and navigation in Visual Studio, no Laravel required.
- **Twig (Visual Studio).** Highlighting, syntax validation, tooltips, completion, navigation, outlining and split view.
- **Smarty (Visual Studio).** Highlighting, tooltips, completion and user extensions.
- **HTML, CSS, JavaScript.** Inside `.php` files you get the same experience as in standalone files. VS Code uses its built-in HTML, CSS and JavaScript extensions.

**New in 2026:** VS Code now supports Twig: highlighting, comments, brackets, folding and basic diagnostics, plus experimental variable completion in `.twig` files ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Blade completes kebab-case component attributes and shorthand attributes (VS Code).

Learn more: [Blade in VS Code](https://docs.devsense.com/vscode/frameworks/laravel), [Twig in Visual Studio](https://docs.devsense.com/vs/editor/twig), [HTML, CSS and JS](https://docs.devsense.com/vscode/editor/html-js-css)

### Frameworks

Laravel facades, WordPress hooks, CodeIgniter libraries: the editor knows your framework's conventions, not only PHP's.

![add_filter() completion listing WordPress hook names such as add_blog_metadata, with the hook's documentation beside the list](https://docs.devsense.com/vscode/frameworks/img/wp-hook-completion.png)

- **Laravel (VS Code).** View and component completion, Blade and Livewire, facades and services, Eloquent local scopes, Eloquent queries and Folio pages.
- **Laravel (Visual Studio).** A new project wizard, facades and real-time facades, Eloquent local scopes and `barryvdh/laravel-ide-helper` support.
- **WordPress (VS Code).** Hook completion and references, hook callback completion, parameter inlay hints and the WordPress code style, without WordPress core in the workspace.
- **CodeIgniter 3 (VS Code).** Library property and view name completion, dynamic property annotations, run, debug and profile. Whole code base analysis is Premium.

**New in 2026:** VS Code completes Symfony services and translation ids, navigates Doctrine magic finders and `mappedBy`, and completes Symfony service and route parameters ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Visual Studio improved Eloquent relations, `Request::user()` and Laravel views ([October](https://www.devsense.com/en/updates/vs/v1-91)). WordPress hook navigation and references arrived in VS Code ([June](vscode-updates-2026-06.md)).

Learn more: [Laravel](https://docs.devsense.com/vscode/frameworks/laravel), [WordPress](https://docs.devsense.com/vscode/frameworks/wordpress), [CodeIgniter 3](https://docs.devsense.com/vscode/frameworks/codeigniter3)

## Run, debug and measure

### Debugging

Set a breakpoint, hit it with Xdebug, and read the values inline next to the code that produced them.

![Debug adornments in VS Code: values such as $request and $key shown inline beside the lines of a Laravel method while stopped in the debugger](https://docs.devsense.com/vscode/debug/img/debug-php-inlines.png)

- **Breakpoints.** Step in, over and out, plus conditional breakpoints, hit counts and logpoints that write to the Debug Console (VS Code).
- **Exceptions.** Break on exceptions, warnings, notices or errors, or only on uncaught exceptions. Mark non-user files to skip (VS Code).
- **Inspect and edit.** Locals, superglobals and watches. Edit variable values, evaluate code in the Debug Console and read inline values for the current statement (VS Code).
- **Docker and remote.** Debug in Docker, over WSL, SSH or Container, or through a DBGp proxy shared by several developers (VS Code).
- **Visual Studio debugger.** Watch, Autos, Locals, Immediate Window, DataTips, tracepoints, SSH tunnels, and the PHP built-in server, IIS or IIS Express. A PHP Tools license is required.

**New in 2026:** VS Code shows function return values after Step Out, displays Xdebug virtual exceptions with clickable stack traces, and warns when a server path matches no path mapping rule ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

Learn more: [debugging in VS Code](https://docs.devsense.com/vscode/debug/), [debugging in Visual Studio](https://docs.devsense.com/vs/debugging/), [Docker](https://docs.devsense.com/vscode/debug/docker)

### Testing

Run one test from the editor, debug it, or profile it, without opening a terminal.

![The VS Code Testing view listing PHPUnit tests, and a test method's menu with Run Test, Debug Test and Reveal in Test Explorer](https://docs.devsense.com/vscode/imgs/test-explorer.gif)

- **Test Explorer.** Lists every PHPUnit, ParaTest and Pest test, with status icons and quick actions in the editor (VS Code).
- **Debug tests.** Start a test in the debugger, also with a custom launch profile (VS Code).
- **Profile tests.** See call times and hot paths for a test, also on a remote machine. Visual Studio profiles PHPUnit tests too.
- **Code coverage.** A Code Coverage panel, with coverage shown in the Explorer and in the source (VS Code).
- **Visual Studio.** A Test Explorer window organised by project, group or suite from `phpunit.xml`. Run or debug all, selected or grouped tests, and create a test case from a template.

**New in 2026:** VS Code completes Pest high-order tests and PHPUnit `#[DataProvider()]` arguments ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)). Visual Studio completes `#[DataProvider]` too and discovers tests without namespaces more reliably ([October](https://www.devsense.com/en/updates/vs/v1-91)).

Learn more: [Test Explorer in VS Code](https://docs.devsense.com/vscode/test-explorer), [testing in Visual Studio](https://docs.devsense.com/vs/testing/test-explorer)

### Profiling

Find the slow call before you guess: see how much time and how many calls each function takes, in the editor, for a real request or a test run.

![The Call Time view in VS Code: functions with calls, self time, time and path, for a request that took 255.56 ms](https://docs.devsense.com/vscode/tools/imgs/profile-calltimes.png)

- **Call times.** Calls, self time and total time for each function (VS Code).
- **Callers and callees.** See what called a function and what it called, with the details of each (VS Code).
- **Hot paths.** The slowest paths are highlighted in the editor, right next to the code you would change (VS Code).
- **Visual Studio.** A Profiling tool window with a Details View: timeline, functions, call graph and memory allocations, with self time and self memory per function, and filters by name, path, and internal or user function. Profiling is Premium there.
- **Tests and frameworks.** Profile PHPUnit tests in both editors, and profile a CodeIgniter 3 app in VS Code.

Learn more: [profiling in VS Code](https://docs.devsense.com/vscode/tools/profiling), [profiling in Visual Studio](https://docs.devsense.com/vs/profiling/overview)

### Composer and PHP setup

Add a package without leaving `composer.json`: complete the name, read its Packagist details and install it.

![Package name completion in composer.json in VS Code: fzaninotto/faker selected, with its Packagist description, abandoned flag, downloads and stars](https://docs.devsense.com/vscode/imgs/composer-complete.gif)

- **composer.json (VS Code).** Package and version completion, tooltips, installed-version inlay hints, update and remove code actions, and abandoned-package diagnostics.
- **Commands (VS Code).** Create a project, require, remove and search packages, and run scripts from a CodeLens.
- **Composer in Visual Studio.** Install packages in a dialog, manage them in Solution Explorer, and read Composer output in the Output pane.
- **PHP version.** In VS Code, choose the analysis version from a picker, `composer.json` or a setting. In Visual Studio, set it in the project properties and PHP Tools installs PHP with Xdebug support.

**New in 2026:** Visual Studio shows a Composer dependencies tree under the Dependencies node to inspect, update or remove packages ([August](https://www.devsense.com/en/updates/vs/v1-90)). VS Code no longer indexes packages outside `vendor` twice, which saves RAM and CPU on projects such as Drupal, and handles long paths in `vendor` on Windows ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

Learn more: [Composer in VS Code](https://docs.devsense.com/vscode/tools/composer), [Composer in Visual Studio](https://docs.devsense.com/vs/project/composer), [PHP version](https://docs.devsense.com/vscode/php-version)

### Projects, remote work and deployment

Open a remote project, change a file, and publish only what changed instead of uploading everything again.

![The Visual Studio Remote Explorer: local changes listed under routes (api.php, channels.php, console.php, web.php), excluded files, and the Remote Browser tree](https://docs.devsense.com/vs/project/imgs/remote-explorer-window.png)

- **Project system (Visual Studio).** PHP projects in Solution Explorer on MSBuild, with templates for a web project, existing code, a Composer project, a Laravel project and a remote project.
- **Project validation (Visual Studio).** Checks PHP, Xdebug, configuration, extensions and IIS site setup.
- **Remote Explorer (Visual Studio).** Browse remote files, upload, revert, compare with the remote, track modified files and manage connections.
- **Publish (Visual Studio).** Incremental publish over FTP, SFTP, FTPS, the file system or Azure, for a whole project or a single file. Project events can run a publish or a custom command.
- **Remote and browser (VS Code).** Develop over WSL, SSH or Container, or use PHP Tools in vscode.dev and github.dev, with limits.

Learn more: [Remote Explorer](https://docs.devsense.com/vs/project/remote-explorer), [remote development in VS Code](https://docs.devsense.com/vscode/remote), [PHP Tools in the browser](https://docs.devsense.com/vscode/installation/phptools-browser)

## AI

### MCP server for AI agents

Your agent asks which classes implement `PaymentGateway`, and the language server answers from analysis, not from grep.

![The tool list of the PHP Language Server MCP server in VS Code: analyze-calls, find-occurences, get-composer-dependencies, php-version and search-symbol, each with a short description](https://docs.devsense.com/vscode/ai/imgs/mcp-tools-list.png)

- **Built in (VS Code).** The MCP server ships with the extension and exposes tools, skills and context to compatible agents.
- **Your agent's editor.** It works in VS Code-based editors that support MCP server providers: VS Code, Cursor, Windsurf and Trae.
- **Real questions.** Agents can ask who calls a method, which classes implement an interface, or where a named route is used.
- **Same facts as the editor.** Tools return what the editor sees, such as a file's problems or the symbol at a position.
- **Beyond VS Code.** The server is also in `devsense-php-ls` and available standalone as `devsense-php-mcp`. You can let agents call the tools without confirmation.

**New in 2026:** The whole MCP server is new. It arrived in VS Code with tools, skills and contexts for agents such as Claude ([September](vscode-updates-2026-09.md), [guide](mcp-server-ai-agents.md)). October added more tools ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

Learn more: [MCP in VS Code](https://docs.devsense.com/vscode/ai/mcp), [MCP for other editors](https://docs.devsense.com/other/mcp/), [features](https://www.devsense.com/en/features)

### IntelliPHP and Starred Suggestions

Complete the whole line, not just the next token, with a model trained on PHP that runs on your machine.

![An animation of a Laravel route, Route::middleware("auth:sanctum")->get("/user", ...), being written and completed with its closure body in VS Code](https://docs.devsense.com/vscode/ai/imgs/intelliphp-vscode.gif)

- **AI completion for PHP.** From short completions to whole lines, from a model trained on PHP code.
- **Local.** The model runs on your computer, so no code leaves your development environment.
- **Starred Suggestions.** After `->`, `?->` or `::`, a local model predicts the most relevant members. The top five get a star and move to the top of the list (Premium).
- **Framework aware.** Laravel, Drupal, WordPress and others.
- **Where it runs.** IntelliPHP is a separate extension in VS Code and part of PHP Tools in Visual Studio. Starred Suggestions also work in Zed, Neovim and Sublime Text with a license key.

**New in 2026:** Starred Suggestions launched in VS Code ([June](vscode-updates-2026-06.md)) and in Visual Studio ([April](https://www.devsense.com/en/updates/vs/v1-89)). VS Code updated the model behind them in May ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).

Learn more: [IntelliPHP in VS Code](https://docs.devsense.com/vscode/ai/intelliphp), [Starred Suggestions](https://docs.devsense.com/vscode/ai/starred-suggestions), [IntelliPHP in Visual Studio](https://docs.devsense.com/vs/editor/intelliphp)

## 2026, update by update

- **January.** New refactorings, auto-import with grouping, advanced generics and a better Laravel experience ([post](vscode-updates-2026-01.md)).
- **March.** Type hierarchy, symbol resolution inside strings, richer hover and navigation results, and WordPress action and filter completion ([post](vscode-updates-2026-03.md)).
- **June.** Starred Suggestions, callback intelligence, WordPress hooks and an updated PHP manual integration ([post](vscode-updates-2026-06.md)).
- **September.** The MCP server, call hierarchy, new code actions, fully qualified name completion and faster completion ([post](vscode-updates-2026-09.md)).
- **December.** Symfony services and translation ids, Twig highlighting and diagnostics, and the new formatter ([changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog)).
- **Visual Studio.** The [April](https://www.devsense.com/en/updates/vs/v1-89), [August](https://www.devsense.com/en/updates/vs/v1-90) and [October](https://www.devsense.com/en/updates/vs/v1-91) releases: Starred Suggestions, faster completion, the Composer tree and constructor promotion actions.

Throughout the year, PHP 8.5 and 8.6 syntax is supported: the pipe operator, `clone` with, the `(void)` cast and PHP 8.6 partial function application ([PFA post](php-8-6-pfa-visualstudio.md)).

## Where we are heading

PHP Tools is moving from a PHP editor extension toward a code intelligence platform. The language server stays the shared source of truth: it feeds the developer in the editor, and it feeds the AI agent next to them through MCP ([September post](vscode-updates-2026-09.md)).

The aim is useful information not only for developers, but also for the tools and AI agents working alongside them. You can expect more semantic navigation, more refactoring, deeper framework and type-system support, and type inference that agrees more often with PHPStan and Psalm. As PHP applications grow, understanding the relationships inside a codebase matters as much as understanding each line.

## Try it

Install [PHP Tools for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode) or [PHP Tools for Visual Studio](https://www.devsense.com/download). The free 30-day trial unlocks all Premium features. Read the [docs](https://docs.devsense.com), ask in the [community forum](https://community.devsense.com) and follow the [VS Code changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) or the [Visual Studio release notes](https://www.devsense.com/en/updates/vs/v1-91). Questions about licenses are answered in the [purchase FAQ](https://www.devsense.com/purchase). Thank you to everyone who sent feedback and bug reports this year.
