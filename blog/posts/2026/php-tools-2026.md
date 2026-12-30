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

PHP Tools is built on a shared language-server architecture, so the same core PHP analysis serves each editor ([PHP 8.6 post](php-8-6-pfa-visualstudio.md)). Features differ by editor, and the sections below say which is which. [PHP Tools for Visual Studio](https://docs.devsense.com/vs/) comes with a Community edition. [PHP Tools for Visual Studio Code](https://docs.devsense.com/vscode/) also runs in Cursor, VSCodium and Google Antigravity, and in the browser on vscode.dev and github.dev with some limits. Zed, Neovim and Sublime Text each have a [documented setup](https://docs.devsense.com/other/), and Premium features need a license key there.

For any other editor that speaks LSP, there is `devsense-php-ls`, the standalone language server on npm, and `phpy` analyzes and formats PHP files from a terminal. The MCP server is built into the VS Code extension and into `devsense-php-ls`.

Since November, the VS Code interface also speaks Czech, German, Spanish, Japanese and Chinese. Some features are free, such as the code style presets and, in VS Code, rename. Others, such as whole-workspace analysis, Starred Suggestions and the customizable formatter, are Premium, and a free 30-day trial unlocks all Premium features in both Visual Studio and VS Code.

## Write and understand code

### IntelliSense

Type `$request->` and the list should show what that variable can be, not every member in the workspace. PHP Tools gets there by indexing the whole workspace and inferring expression, return, property and local variable types as you type. It also reads PHPDoc generics and conditional types, most PHPStan and Psalm annotations, `@mixin` and `.phpstorm.meta.php`.

![A completion list in VS Code for a Drupal query chain: execute is marked with a star and ranked first, with its documentation beside the list](https://docs.devsense.com/vscode/imgs/completionlist-star.png)

Each entry shows its namespace, parameters and deprecation. Typing `(` or `,` brings up signature help with overloads, also for constructors, and tooltips link built-in functions to the PHP manual. Inlay hints name parameters in both editors, and auto-import adds the `use` line for you.

This year, [Starred Suggestions][p06] began putting the most likely members first, in VS Code and in [Visual Studio][vs89]. Typing `\` now lists everything under a namespace and inserts the fully qualified name, and completion is faster on multi-core CPUs in both editors ([VS Code][p09], [Visual Studio][vs90]). VS Code also got more than a hundred generics and Laravel improvements ([changelog][cl]).

Learn more: [completion](https://docs.devsense.com/vscode/editor/completion), [tooltips](https://docs.devsense.com/vscode/editor/tooltips), [PHPDoc](https://docs.devsense.com/vscode/editor/phpdoc)

### Code analysis

A wrong argument type, a missing mandatory argument, a return value that does not match: you should see each one as you type, not at runtime. PHP Tools indexes the workspace, infers types and re-runs diagnostics incrementally, and every problem comes with a diagnostic code. The Visual Studio documentation adds that constructs your project's PHP version does not have are reported as errors.

![The VS Code Problems window listing PHP diagnostics, such as PHP0413 unknown class and PHP0433 case label already handled, in a WordPress project](https://docs.devsense.com/vscode/imgs/problems-window.png)

Opened files are analysed by default. In VS Code, Premium extends that to the entire workspace, without `vendor`. When a rule does not suit your project, VS Code lets you suppress a diagnostic or change its severity through `.editorconfig`, settings or PHPDoc tags.

This year, VS Code started dimming unused class methods, constants and properties, and flagging conditions that are always `false` ([changelog][cl]). Both editors now validate the parameters of closures and indirect calls ([VS Code][p03], [Visual Studio][vs89]), and Visual Studio highlights whole unreachable blocks ([October][vs91]).

Learn more: [Problems in VS Code](https://docs.devsense.com/vscode/problems/), [code validation in Visual Studio](https://docs.devsense.com/vs/code%20validation/code-validation), [diagnostic codes](https://docs.devsense.com/vs/code%20validation/diagnostics)

### Navigation

You open an unfamiliar class and need to know who uses it and what extends it. Go to Definition gets you to the source, and Find All References answers the first question: the screenshot shows 21 references to `site_id` in a WordPress project, grouped by file. CodeLens above classes, functions, properties and constants adds references, implementations, overrides and trait uses, in both editors.

![Find All References for site_id in a WordPress project: a peek view with 21 references grouped by file](https://docs.devsense.com/vscode/imgs/find-all-refs.gif)

VS Code also has Go to Implementation, Open Symbol by Name, and incoming and outgoing call hierarchy and type hierarchy for classes, interfaces and traits from the context menu. Visual Studio offers Navigate To, Class View and the Navigation Bar, and lets you browse inside Composer packages and PHAR archives with IntelliSense.

This year, call hierarchy ([September][p09]) and type hierarchy ([March][p03]) arrived in VS Code. In VS Code, references and navigation also reach string literals such as WordPress hook names ([June][p06]), and in Visual Studio, Ctrl+Click on `"show"` goes to the method it names ([April][vs89]).

Learn more: [navigation](https://docs.devsense.com/vscode/editor/navigation), [CodeLens](https://docs.devsense.com/vscode/editor/code-lens), [type hierarchy](https://docs.devsense.com/vscode/tools/type-hierarchy)

### Refactoring and code actions

Press `Ctrl+.` on a symbol and pick the fix: add the missing `use`, implement the abstract methods, or extract a block into a function. In VS Code, extract works for functions, constants and interfaces, with a preview, as in the animation where the new function is still called `myfunction`.

![Extracting a block of code into a new function in VS Code, with the rename prompt for the new function name myfunction](https://docs.devsense.com/vscode/imgs/extract-function.gif)

Rename Symbol works across the project and takes PHPDoc and dynamic constructs into account, with Rename with Preview in Visual Studio. Generators write getters and setters, PHPDoc blocks, missing abstract methods and properties, overrides and promoted constructor properties. VS Code documents 32 more quick fixes, such as short array syntax, null coalescing and the null-safe operator, and any action can be marked as auto-fix to apply on save.

This year, rename in VS Code moved to the free tier without limits ([changelog][cl]). Promoting a field to a constructor property is new in VS Code ([September][p09]) and in Visual Studio ([October][vs91]), and both editors can simplify spread operators ([January][p01], [Visual Studio April][vs89]).

Learn more: [code actions](https://docs.devsense.com/vscode/code%20actions/overview), [all actions](https://docs.devsense.com/vscode/code%20actions/list), [suggestions in Visual Studio](https://docs.devsense.com/vs/editor/suggestions)

### Code formatting

Pick PSR-12, Laravel, WordPress or Drupal, press `Shift+Alt+F`, and the file matches your team's style. The presets are free, PSR-12 is the default, and PSR-2, PER, Allman, K&R and Joomla are there too. In VS Code you can format a document or a selection, on type, on save and on paste, and `.editorconfig` is read first and wins over editor settings.

![Format Document on a fibb() function in VS Code: before, uneven spacing; after, normalized spacing and braces](https://docs.devsense.com/vscode/imgs/format-document.gif)

Customizing individual rules is Premium. Visual Studio formats HTML and PHP mixed in one file, and this year it started reading `.editorconfig` and IntelliJ IDEA formatting directives ([August][vs90]).

VS Code also got a new formatter engine this year that changes only what it needs and never changes behaviour. It formats HTML, JavaScript and CSS in PHP, Blade and Twig files, supports Format Selection in mixed files and `@formatter:off`, and adds seven settings for the casing of keywords, type keywords, magic constants and casts, short cast names, and spacing inside cast parentheses and around type operators ([changelog][cl]).

Learn more: [formatting](https://docs.devsense.com/vscode/formatting/), [code styles](https://docs.devsense.com/vscode/formatting/code-styles), [.editorconfig](https://docs.devsense.com/vscode/editor/editorconfig)

### Templates and web languages

Your templates deserve the same IntelliSense as your PHP. In a Blade view in VS Code, typing `x-` lists the available components, such as `x-dynamic-component` and `x-filament-actions`, and directive and view completion and navigation work as well, including Livewire actions. In Visual Studio, Blade gets highlighting, tooltips, completion and navigation, and no Laravel project is required.

![Blade component completion in VS Code: typing x- in a Blade view lists the available components, such as x-dynamic-component and x-filament-actions](https://docs.devsense.com/vscode/imgs/blade-components.gif)

Visual Studio also covers Twig, with highlighting, syntax validation, tooltips, completion, navigation, outlining and split view, and Smarty, with highlighting, tooltips, completion and user extensions. Inside `.php` files, HTML, CSS and JavaScript work as they do in standalone files, and VS Code uses its built-in extensions for them.

This year, VS Code gained Twig support: highlighting, comments, brackets, folding and basic diagnostics, plus experimental variable completion in `.twig` files ([changelog][cl]). Blade in VS Code now completes kebab-case component attributes and shorthand attributes.

Learn more: [Blade in VS Code](https://docs.devsense.com/vscode/frameworks/laravel), [Twig in Visual Studio](https://docs.devsense.com/vs/editor/twig), [HTML, CSS and JS](https://docs.devsense.com/vscode/editor/html-js-css)

### Frameworks

Laravel facades, WordPress hooks, CodeIgniter libraries: your framework has conventions that plain PHP analysis does not see. In VS Code, Laravel support covers view and component completion, Blade and Livewire, facades and services, Eloquent local scopes and queries, and Folio pages. For WordPress it completes hook names as you type `add_filter(`, with their documentation, and also hook callbacks, parameter inlay hints and the WordPress code style, without WordPress core in the workspace.

![add_filter() completion listing WordPress hook names such as add_blog_metadata, with the hook's documentation beside the list](https://docs.devsense.com/vscode/frameworks/img/wp-hook-completion.png)

Visual Studio has a Laravel project wizard, facades and real-time facades, Eloquent local scopes and `barryvdh/laravel-ide-helper` support. CodeIgniter 3 in VS Code gets library property and view name completion, and you can run, debug and profile the app; whole code base analysis is Premium.

This year, VS Code started completing Symfony services and translation ids and navigating Doctrine magic finders and `mappedBy` ([changelog][cl]), and WordPress hook navigation and references arrived ([June][p06]). Visual Studio improved Eloquent relations, `Request::user()` and Laravel views ([October][vs91]). VS Code also completes Symfony service and route parameters.

Learn more: [Laravel](https://docs.devsense.com/vscode/frameworks/laravel), [WordPress](https://docs.devsense.com/vscode/frameworks/wordpress), [CodeIgniter 3](https://docs.devsense.com/vscode/frameworks/codeigniter3)

## Run, debug and measure

### Debugging

You set a breakpoint, Xdebug stops on it, and the question is what `$request` and `$key` hold right now. In VS Code the values appear inline, next to the lines of the method that produced them. You can also read locals and superglobals, add watches, edit a variable, or evaluate code in the Debug Console.

![Debug adornments in VS Code: values such as $request and $key shown inline beside the lines of a Laravel method while stopped in the debugger](https://docs.devsense.com/vscode/debug/img/debug-php-inlines.png)

Breakpoints can be conditional, count hits or write a message to the Debug Console instead of stopping. You can break on exceptions, warnings, notices or errors, or only on uncaught exceptions, and mark non-user files to skip. VS Code also debugs in Docker, over WSL, SSH or Container, or through a DBGp proxy shared by several developers.

This year, VS Code started showing function return values after Step Out, displaying Xdebug virtual exceptions with clickable stack traces, and warning when a server path matches no path mapping rule ([changelog][cl]). In Visual Studio, you get Watch, Autos, Locals, the Immediate Window and DataTips, and the PHP built-in server, IIS or IIS Express; that debugger needs a PHP Tools license.

Learn more: [debugging in VS Code](https://docs.devsense.com/vscode/debug/), [debugging in Visual Studio](https://docs.devsense.com/vs/debugging/), [Docker](https://docs.devsense.com/vscode/debug/docker)

### Testing

You want to run one test, debug it or profile it, without opening a terminal. In VS Code, the Test Explorer lists every PHPUnit, ParaTest and Pest test with status icons, and each test method gets Run Test and Debug Test right in the editor, also with a custom launch profile.

![The VS Code Testing view listing PHPUnit tests, and a test method's menu with Run Test, Debug Test and Reveal in Test Explorer](https://docs.devsense.com/vscode/imgs/test-explorer.gif)

Profiling a test shows call times and hot paths, also on a remote machine, and a Code Coverage panel shows coverage in the Explorer and in the source. Visual Studio has its own Test Explorer window, organised by project, group or suite from `phpunit.xml`. It runs or debugs all, selected or grouped tests, creates a test case from a template and profiles PHPUnit tests too.

This year, VS Code started completing Pest high-order tests and PHPUnit `#[DataProvider()]` arguments ([changelog][cl]). Visual Studio completes `#[DataProvider]` as well and discovers tests without namespaces more reliably ([October][vs91]).

Learn more: [Test Explorer in VS Code](https://docs.devsense.com/vscode/test-explorer), [testing in Visual Studio](https://docs.devsense.com/vs/testing/test-explorer)

### Profiling

Before you guess which call is slow, measure it. The Call Time view in VS Code lists functions with their calls, self time, total time and path, here for a request that took 255.56 ms, and for any function you can see what called it and what it called, with the details of each. You see this in the editor, for a real request or a test run.

![The Call Time view in VS Code: functions with calls, self time, time and path, for a request that took 255.56 ms](https://docs.devsense.com/vscode/tools/imgs/profile-calltimes.png)

The slowest paths are highlighted in the editor, right next to the code you would change. You can profile a real request, a PHPUnit test in both editors, or a CodeIgniter 3 app in VS Code.

Visual Studio has a Profiling tool window with a Details View: timeline, functions, call graph and memory allocations, with self time and self memory per function, and filters by name, path, and internal or user function. Profiling is Premium there.

Learn more: [profiling in VS Code](https://docs.devsense.com/vscode/tools/profiling), [profiling in Visual Studio](https://docs.devsense.com/vs/profiling/overview)

### Composer and PHP setup

Adding a package should not mean leaving `composer.json`. In VS Code, package and version completion shows Packagist details as you type, as in the screenshot where `fzaninotto/faker` is selected with its description, abandoned flag, downloads and stars. Code actions update or remove a package, and inlay hints show the installed version.

![Package name completion in composer.json in VS Code: fzaninotto/faker selected, with its Packagist description, abandoned flag, downloads and stars](https://docs.devsense.com/vscode/imgs/composer-complete.gif)

VS Code commands create a project, require, remove and search packages, and run scripts from a CodeLens. In Visual Studio, you install packages in a dialog, manage them in Solution Explorer and read Composer output in the Output pane. The PHP version for analysis comes from a picker, `composer.json` or a setting in VS Code, and from the project properties in Visual Studio, where PHP Tools also installs PHP with Xdebug support.

This year, Visual Studio got a Composer dependencies tree under the Dependencies node, to inspect, update or remove packages ([August][vs90]). VS Code no longer indexes packages outside `vendor` twice, which saves RAM and CPU on projects such as Drupal, and handles long paths in `vendor` on Windows. The default PHP language level is now 8.6 ([changelog][cl]).

Learn more: [Composer in VS Code](https://docs.devsense.com/vscode/tools/composer), [Composer in Visual Studio](https://docs.devsense.com/vs/project/composer), [PHP version](https://docs.devsense.com/vscode/php-version)

### Projects, remote work and deployment

You open a remote project, change a file, and want to publish only what changed instead of uploading everything again. In Visual Studio, the Remote Explorer lists local changes, excluded files and the remote tree; the screenshot shows the changed route files `api.php` and `web.php`. From there you can browse remote files, upload, revert, compare with the remote and manage connections.

![The Visual Studio Remote Explorer: local changes listed under routes (api.php, channels.php, console.php, web.php), excluded files, and the Remote Browser tree](https://docs.devsense.com/vs/project/imgs/remote-explorer-window.png)

Publish is incremental, over FTP, SFTP, FTPS, the file system or Azure, for a whole project or a single file, and project events can run a publish or a custom command. Projects live in Solution Explorer on MSBuild, with templates for a web project, existing code, a Composer project, a Laravel project and a remote project, and project validation checks PHP, Xdebug, configuration, extensions and IIS site setup.

VS Code takes another route: you develop over WSL, SSH or Container, or use PHP Tools in vscode.dev and github.dev, with limits.

Learn more: [Remote Explorer](https://docs.devsense.com/vs/project/remote-explorer), [remote development in VS Code](https://docs.devsense.com/vscode/remote), [PHP Tools in the browser](https://docs.devsense.com/vscode/installation/phptools-browser)

## AI

### MCP server for AI agents

Your agent asks which classes implement `PaymentGateway`, and the language server answers from analysis, not from grep. That is the idea of the MCP server: agents can ask who calls a method, which classes implement an interface or where a named route is used, and get what the editor sees, such as a file's problems or the symbol at a position.

![The PHP Language Server entry in the VS Code tools list, with five tools enabled and a short description next to each](imgs/vscode-updates-2026-09/mcp-tools.png)

In VS Code the server ships with the extension and exposes tools, skills and context to compatible agents. It works in editors that support MCP server providers: VS Code, Cursor, Windsurf and Trae. Outside VS Code, it is in `devsense-php-ls` and available standalone as `devsense-php-mcp`.

The whole MCP server is new this year. It arrived in VS Code with tools, skills and contexts for agents such as Claude ([September][p09], [guide](mcp-server-ai-agents.md)), and October added more tools ([changelog][cl]).

Learn more: [MCP in VS Code](https://docs.devsense.com/vscode/ai/mcp), [MCP for other editors](https://docs.devsense.com/other/mcp/), [features](https://www.devsense.com/en/features)

### IntelliPHP and Starred Suggestions

You are writing a route and you know the shape of the line before you finish typing it. IntelliPHP completes the whole line, not just the next token, with a model trained on PHP code. The animation shows a Laravel route, `Route::middleware("auth:sanctum")->get("/user", ...)`, being written and completed with its closure body.

![An animation of a Laravel route, Route::middleware("auth:sanctum")->get("/user", ...), being written and completed with its closure body in VS Code](https://docs.devsense.com/vscode/ai/imgs/intelliphp-vscode.gif)

The model runs on your computer, so no code leaves your development environment, and it knows Laravel, Drupal, WordPress and others. Starred Suggestions work at another moment: after `->`, `?->` or `::`, a local model predicts the most relevant members, and the top five get a star and move to the top of the list (Premium). IntelliPHP is a separate extension in VS Code and part of PHP Tools in Visual Studio, and Starred Suggestions also work in Zed, Neovim and Sublime Text with a license key.

This year, Starred Suggestions launched in VS Code in March ([June post][p06]) and in Visual Studio in April ([April][vs89]). In May, VS Code updated the model behind them ([changelog][cl]).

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

The aim is useful information not only for developers, but also for the tools and AI agents working alongside them. The direction is more semantic navigation, more refactoring, and deeper framework and type-system support. As PHP applications grow, understanding the relationships inside a codebase matters as much as understanding each line.

## Try it

Install [PHP Tools for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode) or [PHP Tools for Visual Studio](https://www.devsense.com/download). The free 30-day trial unlocks all Premium features. Read the [docs](https://docs.devsense.com), ask in the [community forum](https://community.devsense.com) and follow the [VS Code changelog](https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog) or the [latest Visual Studio release notes](https://www.devsense.com/en/updates/vs/v1-91). Licenses and plans are on the [pricing](https://www.devsense.com/purchase) page. Thank you to everyone who sent feedback and bug reports this year.

[cl]: https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog
[p01]: vscode-updates-2026-01.md
[p03]: vscode-updates-2026-03.md
[p06]: vscode-updates-2026-06.md
[p09]: vscode-updates-2026-09.md
[vs89]: https://www.devsense.com/en/updates/vs/v1-89
[vs90]: https://www.devsense.com/en/updates/vs/v1-90
[vs91]: https://www.devsense.com/en/updates/vs/v1-91
