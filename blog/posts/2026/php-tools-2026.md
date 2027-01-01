---
title: "PHP Tools in 2026: The PHP IDE in Your Editor"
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

# PHP Tools in 2026: The PHP IDE in Your Editor and AI Agent

PHP Tools by DEVSENSE brings a complete PHP IDE into the editor and the AI agent you already use: IntelliSense, code analysis, refactoring, debugging, testing, profiling, Composer integration and an MCP server for AI agents work together across Visual Studio, VS Code and other editors, or even CLI.

The result is not a collection of isolated pieces, but a continuous part of the way you write, review and maintain code. PHP Tools understands PHP types, conventions, frameworks and the whole workspace—not only the file in front of you - and its formatting goes with you too, from formatting as you type and formatting a selection to cleaning up PHP inside Blade and Twig templates.

This post shows those capabilities, fast local AI suggestions, debugging, and an agent beside you.

<!-- more -->

![A PHP file in the editor with PHP Tools: completion for the real type, a hover explaining a symbol, a diagnostic for an undefined method and unused code dimmed](imgs/php-tools-2026/php-ide-intro-2026.png)

## It knows what your code means

You type `$request->` and the editor understands how the underlying framework constructs your application. PHP Tools indexes the whole workspace and infers the type based on annotations, conventions, PHP manual notes, or return values, as you type, so the list contains what that variable can really be.

It keeps following types through the places where PHP hides them. Take a factory that returns whatever class you hand it:

```php
/**
 * @template T of object
 * @param class-string<T> $class
 * @return T
 */
function make(string $class): object {
    return new $class();
}

$gateway = make(StripeGateway::class);
```

Type `$gateway->` on the next line and the list shows `StripeGateway`'s members, not a bare `object`'s. PHPDoc generics and most PHPStan and Psalm annotations feed the same inference. This year VS Code got more than a hundred improvements to generics and Laravel, covering models, factories and `class-string<>`. It also infers closure parameters in `array_map()` and `array_filter()`, and it uses the known users of a trait when it types code inside one.

A correct list can still be a long one, so order matters too. **Starred Suggestions**, new this year in both editors, puts a star on the members you are most likely to want and moves them to the top. After `->`, `?->` or `::`, a model running on your own machine picks the top five, and no code leaves your computer.

![A completion list in VS Code for a Drupal query chain: execute is marked with a star and ranked first, with its documentation beside the list](https://docs.devsense.com/vscode/imgs/completionlist-star.png)

IntelliPHP, trained on PHP code and running local as well, goes from short completions to whole lines. Completion itself was rebuilt for multi-core CPUs in both editors, and in Visual Studio the list now appears almost instantly, most visibly in large projects. And when you can't remember where a class lives, type `\` and PHP Tools lists everything under that namespace and inserts the fully qualified name.

Docs: [completion][d-completion], [tooltips][d-tooltips], [PHPDoc][d-phpdoc].

## Mistakes, before you run them

Most production bugs are not clever. A closure gets called with one argument too few. A branch can never run because the condition above it already ruled it out. PHP Tools builds an index of everything in the workspace, infers variable types and runs its checks incrementally while you type, so you see these before you run anything.

![PHP Tools diagnostics in the editor: a closure called with too few arguments is underlined, a condition that is always false is flagged, and the code that can never run is dimmed](imgs/php-tools-2026/diagnostics-2026.png)

Both editors now validate the parameters of closures and indirect calls, so a call like `$total(1)` is flagged as you type it. VS Code also notices conditions that always evaluate to false. Code that can never run is dimmed as a whole block, in both editors, and VS Code dims unused class methods, constants and properties too. Visual Studio checks callable syntax and calls through `__invoke()`.

The checks reach into the corners where PHP makes mistakes easy. A callback passed as a string, for example, is validated in VS Code. And analysis survives code that doesn't parse yet: an error-tolerant parser, improved in both editors this year, keeps IntelliSense and diagnostics running while you are mid-edit.

![The VS Code Problems window listing PHP diagnostics, such as PHP0413 unknown class and PHP0433 case label already handled, in a WordPress project](https://docs.devsense.com/vscode/imgs/problems-window.png)

VS Code analyses the files you have open by default; checking the entire workspace is a Premium feature. Visual Studio reports constructs that don't exist in your project's PHP version as errors. And when a diagnostic doesn't suit your codebase, you can change its severity or suppress it in `.editorconfig`, `settings.json` or a PHPDoc tag.

Docs: [problems in VS Code][d-problems], [code validation in Visual Studio][d-validation].

## Find your way, then change it safely

Say you need to change a method that half the codebase touches. Before you rename anything, you want to know who uses it, and in PHP some of the users never write the name as code. A WordPress hook is a string. So is the method in `new ReflectionMethod(Order::class, 'refund')`.

Find All References in VS Code now reads those strings. Ask for the references to `refund` and the Reflection call is in the list, next to the ordinary calls, and a WordPress hook is found by its name wherever the name appears as a string. Navigation and rename follow the same strings. Visual Studio does it too: Ctrl+Click on a name in quotes, such as `"show"`, jumps to the method.

![Find All References for site_id in a WordPress project: a peek view with 21 references grouped by file](https://docs.devsense.com/vscode/imgs/find-all-refs.gif)

Seeing the callers is half of it. In VS Code, Call Hierarchy lists the incoming and outgoing calls from the context menu, and Type Hierarchy walks classes, interfaces and traits.

Then you make the change. Rename in VS Code is free for everyone, with no limits, and it handles Laravel better than before. Visual Studio's rename covers names in quotes and references inside grouped `use` statements. If a field should have been a constructor property all along, promoting it is a code action in both editors, and Visual Studio keeps the attributes.

## It speaks your framework

Frameworks hide meaning in strings and conventions: a route name, a translation id, a hook name. An editor that only sees PHP has nothing to complete there. PHP Tools reads the conventions.

In a Laravel Blade view, type `<x-` and your components appear, with their attributes. Directives complete, the PHP inside them gets the full editor, and Livewire actions complete too, down to `View::layout()` and `title()`. Routes get the same treatment: controller actions complete, and Spatie's named routes are navigable. Laravel's `Storage::fake` and Pest's `actingAs()` are supported too.

![Blade component completion in VS Code: typing x- in a Blade view lists the available components, such as x-dynamic-component and x-filament-actions](https://docs.devsense.com/vscode/imgs/blade-components.gif)

This year VS Code learned Folio route names and route parameters, and Blade's kebab-case and shorthand component attributes. In Visual Studio the work went into Eloquent: relationship properties, generic relationship types, factories and view types, plus the right types from `resolve()`, `App::makeWith()` and `Request::user()`. And more!

Symfony support came to VS Code late in the year. `services.yaml` completes services, and translation ids complete, navigate and preview in English. Attribute routes are navigable, and service and route parameters complete as well. Doctrine's magic finders complete their property names, and `mappedBy` values are navigable.

WordPress developers get hook names with their documentation as they type `add_filter(`, navigation and references for hooks, and completion for your own actions and filters, without WordPress core in the workspace. Visual Studio discovers and navigates hooks as well.

Visual Studio already highlights, validates and completes Twig. This year VS Code got it too: highlighting, comments, brackets, folding, basic diagnostics and experimental variable completion in `.twig` files. In Symfony projects, Twig template parameters complete too.

Docs: [Laravel][d-laravel], [WordPress][d-wordpress].

## Formatting your team agrees on

Formatting is easy to agree on and hard to keep agreed. Someone's editor reflows a file, the diff lights up, and the review turns into a conversation about whitespace. PHP Tools respects `settings.json`, `.editorconfig` and IntelliJ's `ij_php_*` directives, so the whole team can share one style. The **CodeStyle** presets make it easy to setup: PSR-12 by default, plus PER, Laravel, WordPress, Drupal and others. Run the formatter [on save](https://docs.devsense.com/vscode/formatting/?h=formatOnSave#triggering-format), on paste or as you type `;` and `}`.

![Format Selection in VS Code on mixed PHP and HTML: the selected lines get HTML nesting and PHP spacing fixed, the lines outside the selection stay as they are](imgs/php-tools-2026/format-selection-2026.png)

This year, the PHP Tools language server and the VS Code extension got a new formatter. It's super fast, it has over 100 formatting settings, it works anywhere, and it allows you to format selection or on type even if the rest of your code is broken.

It also formats the HTML, CSS and JavaScript inside `.php`, Blade and Twig files, and Format Selection works in those mixed files. New settings cover things such as the casing of keywords, magic constants and casts. And when you have a hand-aligned or generated code fragments you'd rather keep, fence it off:

```php
// @formatter:off
$matrix = [
    [ 12,  0,  0 ],
    [  0, 13,  0 ],
    [  0,  0, 14 ],
];
// @formatter:on
```

Docs: [formatting][d-formatting], [code styles][d-codestyles].

## When it runs: debug, test, measure

You set a breakpoint, Xdebug stops on it, and the question is what `$request` and `$key` hold right now. In VS Code the values appear inline, next to the lines that produced them.

![Debug adornments in VS Code: values such as $request and $key shown inline beside the lines of a Laravel method while stopped in the debugger](https://docs.devsense.com/vscode/debug/img/debug-php-inlines.png)

You step out of a function and, this year, you see what it returned. An Xdebug virtual exception shows up with a clickable stack trace (Xdebug 3.5 and later). If the path on the server matches none of your `pathMapping` rules, you get a warning. The same debugging works in Docker, over WSL, SSH or in a container. Visual Studio gives you Watch, Autos, Locals, the Immediate Window and DataTips.

A test fails. In VS Code you run it from the Test Explorer, and if the failure is not obvious you debug that same test. It works for PHPUnit, ParaTest and Pest. Visual Studio groups PHPUnit tests by project, group or suite, as `phpunit.xml` defines them.

Then a request turns out to be slow. In VS Code you start it from a launch profile in Profiling Mode and open the result: call times, callers and callees, with the hot paths highlighted in the editor. You can also profile a test run from the Test Explorer. Visual Studio has a profiling window with a timeline, a call graph and memory allocations.

Docs: [debugging in VS Code][d-debug], [Test Explorer][d-test], [profiling][d-profile].

## Your AI agent, with a PHP brain

Ask an agent which methods call `calculateTotal()`, which classes implement `PaymentGateway`, or where a route named `checkout` is used, and it reads files and guesses. In a large codebase, guessing is where the wrong answers come from.

PHP Tools offers different kinds of AI help for different jobs. **[IntelliPHP][d-intelliphp]** is a separate VS Code extension that suggests PHP text inline, from short completions to whole lines and snippets. Its PHP-trained model runs locally, so your code stays on your machine; accept a suggestion with Tab or keep typing.

**[Starred Suggestions][d-starred]** works inside PHP Tools' completion list instead. After `->`, `?->` or `::`, its local model ranks likely members and marks the top five with a star. It helps you choose among PHP-aware IntelliSense results; it does not generate inline code, and it is distinct from the IntelliPHP extension.

The MCP server does a third job: it gives compatible AI agents access to PHP Tools' workspace-aware information. The agent still writes and changes code; it can ask PHP Tools about symbols, references, calls and diagnostics rather than guessing from files alone. MCP provides tools, not the AI model, so whether the connected agent runs locally or sends information to a service depends on that agent and its configuration.

![An AI agent asks which methods call calculateTotal(); over MCP the PHP Tools language server answers with the exact callers, file and line](imgs/php-tools-2026/ai-agent-mcp-2026.png)

The integrated server is available in VS Code and compatible editors that support its MCP integration, including Cursor, Windsurf and Trae. Antigravity can be connected manually. Codex compatibility followed in October. You can keep approval prompts for tool calls or configure the editor to run them without confirmation; the server can also be enabled or disabled in settings.

For standalone language-server and MCP setups, see [PHP Tools from the terminal](#php-tools-from-the-terminal).

Docs: [MCP server][d-mcp].

## One engine, every editor

You probably don't live in one editor. PHP Tools is built on a shared language-server architecture, but the available features depend on the editor and how you connect it:

| Where you work | PHP Tools integration | What to know |
| --- | --- | --- |
| Visual Studio | Dedicated extension | Community edition is supported. Starred Suggestions is available, alongside the Visual Studio-specific workflows described above. |
| VS Code and compatible editors | Official VS Code extension | Also works in compatible forks such as Cursor, VSCodium and Google Antigravity. `vscode.dev` and `github.dev` have some limitations. IntelliPHP is a separate VS Code extension; MCP support depends on whether the editor supports the integration. |
| Other LSP editors | `devsense-php-ls` | Zed, Neovim, Sublime Text and other LSP clients can use the language server. Premium features require a license; Starred Suggestions is available in Zed, Neovim and Sublime Text with a license. |
| Terminal | `devsense-php-ls`, `devsense-php-mcp`, `phpy` | Language-server and MCP services, plus direct PHP file analysis and formatting; see the section below. |

![The PHP Tools core analysis, PHP 5.4 to 8.6, behind Visual Studio, VS Code and its forks, vscode.dev, Zed, Neovim, Sublime Text, any LSP editor and the terminal](imgs/php-tools-2026/one-engine-2026.png)

Visual Studio 2022 and 2026 are supported, and most of this year's improvements reached Visual Studio 2019 as well. In projects such as Drupal, packages outside `vendor` are no longer indexed twice, which saves memory and CPU. On Alpine and other musl-based Linux, the VS Code installer works again and `devsense-php-ls` supports linux-musl.

Since November, the VS Code interface speaks Czech, German, Spanish, Japanese and Chinese. And on the language side, PHP Tools supports PHP 5.4 to 8.6, including the new PHP 8.5 and 8.6 syntax, from the pipe operator and the `(void)` cast to partial function application; in VS Code, the default language level is now 8.6.

Docs: [other editors][d-other].

## PHP Tools from the terminal

Not every PHP task starts in an IDE. PHP Tools provides standalone Node.js tools for editor integrations, AI agents and direct command-line analysis:

- **[`phpy`][d-phpy]** analyzes and formats PHP files directly from the command line, without opening an editor. Install it with:

  ```sh
  npm install --global phpy
  ```

- **[`devsense-php-ls`][d-lsp]** is the standalone language server for editors that speak the Language Server Protocol (LSP). It also includes an MCP server in one process, so an agent can use PHP Tools' code intelligence without starting a separate MCP process. Install it with:

  ```sh
  npm install --global devsense-php-ls
  ```

- **[`devsense-php-mcp`][d-mcp-standalone]** is a standalone MCP server for connecting compatible AI applications to PHP-aware tools.

  ```sh
  npm install --global devsense-php-mcp
  ```

## 2026, month by month

Here are a few highlights from the [VS Code changelog][cl], month by month:

- **January — Keep coding with an error-tolerant parser.** IntelliSense and diagnostics can recover from syntax errors as you edit, so a half-written change does not leave the rest of the file without useful PHP support.
- **February — Stronger Laravel and Pest support.** PHP Tools understands more Laravel testing patterns and Pest conventions, bringing relevant completion and type information into everyday test code.
- **March — Starred Suggestions put likely completions first.** Find the member you need with less typing, and use Type Hierarchy to explore relationships between classes and interfaces.
- **April — Expanded Laravel and Livewire intelligence.** Framework-aware completion helps you work with controller actions and Livewire views without leaving the editor to look up conventions.
- **May — More complete WordPress support.** Better handling of WordPress's type conventions improves completion and cuts down on misleading diagnostics in plugin and theme code.
- **June — Navigate framework concepts, not just PHP identifiers.** Find references and navigate callable strings and WordPress hooks, making convention-based code easier to understand and change safely.
- **July — Refactor and modernize APIs in place.** Quick fixes for deprecated symbols can apply their suggested replacements directly, keeping maintenance work close to the code.
- **August — Faster, smarter completion across the project.** Multi-core performance improvements keep suggestions responsive, while fully qualified name completion makes symbols easier to discover.
- **September — PHP Tools brings code intelligence to AI agents.** The integrated MCP server lets compatible agents query PHP-aware tools, and Call Hierarchy helps developers trace how code is connected.
- **October — PHP 8.6's partial function application gets editor support.** Type inference, signature help and inlay hints make the new callable syntax practical to write and understand.
- **November — Doctrine ORM joins the framework intelligence.** Magic finder completion and relationship navigation help developers move between ORM queries and the properties that back them.
- **December — A new formatter and broader template support.** Format PHP alongside HTML, JavaScript and CSS in mixed files, while Symfony and Twig support brings framework-aware completion into more of the project.

Visual Studio followed its own releases: [April][vs89] brought Starred Suggestions, [August][vs90] the rebuilt completion and the Composer tree, and [October][vs91] the constructor promotion action.

## Try it

Install PHP Tools for [VS Code][install-code] (also on [open-vsx][open-vsx]) or for [Visual Studio][install-vs]. In VS Code, run `PHP Tools: Begin Free Trial`; in Visual Studio the 30-day trial starts on its own. It unlocks every Premium feature, among them whole-workspace analysis, Starred Suggestions and the customizable formatter. Code style presets, and rename in VS Code, stay free. Licenses and plans are on the [pricing][pricing] page.

Questions and bug reports go to the [community forum][forum]. Thank you to everyone who sent feedback this year.

[cl]: https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog
[d-intelliphp]: https://docs.devsense.com/vscode/ai/intelliphp/
[d-starred]: https://docs.devsense.com/vscode/ai/starred-suggestions/
[d-lsp]: https://docs.devsense.com/other/lsp/
[d-mcp-standalone]: https://docs.devsense.com/other/mcp/
[d-phpy]: https://docs.devsense.com/other/phpy/
[vs89]: https://www.devsense.com/en/updates/vs/v1-89
[vs90]: https://www.devsense.com/en/updates/vs/v1-90
[vs91]: https://www.devsense.com/en/updates/vs/v1-91
[install-code]: https://marketplace.visualstudio.com/items?itemName=DEVSENSE.phptools-vscode
[open-vsx]: https://open-vsx.org/extension/devsense/phptools-vscode
[install-vs]: https://www.devsense.com/download
[pricing]: https://www.devsense.com/purchase
[forum]: https://community.devsense.com
[d-completion]: https://docs.devsense.com/vscode/editor/completion
[d-tooltips]: https://docs.devsense.com/vscode/editor/tooltips
[d-phpdoc]: https://docs.devsense.com/vscode/editor/phpdoc
[d-problems]: https://docs.devsense.com/vscode/problems/
[d-validation]: https://docs.devsense.com/vs/code%20validation/code-validation
[d-laravel]: https://docs.devsense.com/vscode/frameworks/laravel
[d-wordpress]: https://docs.devsense.com/vscode/frameworks/wordpress
[d-formatting]: https://docs.devsense.com/vscode/formatting/
[d-codestyles]: https://docs.devsense.com/vscode/formatting/code-styles
[d-debug]: https://docs.devsense.com/vscode/debug/
[d-test]: https://docs.devsense.com/vscode/test-explorer
[d-profile]: https://docs.devsense.com/vscode/tools/profiling
[d-mcp]: https://docs.devsense.com/vscode/ai/mcp
[d-other]: https://docs.devsense.com/other/
