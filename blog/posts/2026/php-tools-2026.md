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

Your AI agent can read every file in your PHP project, and it still has to guess which `PaymentGateway::charge()` a call resolves to. It sees text. Which classes implement the interface, which methods call each other, how the application is wired together: it has to work all of that out from raw files.

You know the feeling from the human side. In a project that has outgrown anyone's memory, you stop trusting your own guess about which `save()` this is, and you go and check.

PHP Tools by DEVSENSE exists to make that check unnecessary. It reads your code the way PHP does: types, frameworks, the whole workspace, not just the file in front of you. In 2026 that understanding got faster and deeper, and agents can now ask for it directly. The rest of this post walks through what that looks like in practice, from the first completion to the agent beside you, and closes with what shipped, month by month.

<!-- more -->

## It knows what your code means

You type `$request->` and an editor without types offers every method it has ever heard of. What you wanted was the list for the object you are actually holding. PHP Tools indexes the whole workspace and infers the type of every expression, return value, property and local variable as you type, so the list contains what that variable can really be.

It keeps following types through the places where PHP hides them. Take a factory that returns whatever class you hand it:

```php
/**
 * @template T of object
 * @param class-string<T> $class
 * @return T
 */
function make(string $class): object
{
    return new $class();
}

$gateway = make(StripeGateway::class);
```

Type `$gateway->` on the next line and the list shows `StripeGateway`'s members, not a bare `object`'s. PHPDoc generics and conditional types, most PHPStan and Psalm annotations, `@mixin` and `.phpstorm.meta.php` feed the same inference. This year VS Code got more than a hundred improvements to generics and Laravel, covering models, factories and `class-string<>`. Since October it also infers closure parameters in `array_map()` and `array_filter()`, and it uses the known users of a trait when it types code inside one.

A correct list can still be a long one, so order matters too. Starred Suggestions, new this year in both editors, puts a star on the members you are most likely to want and moves them to the top. After `->`, `?->` or `::`, a model running on your own machine picks the top five, and no code leaves your computer.

![A completion list in VS Code for a Drupal query chain: execute is marked with a star and ranked first, with its documentation beside the list](https://docs.devsense.com/vscode/imgs/completionlist-star.png)

IntelliPHP, trained on PHP code and local as well, goes from short completions to whole lines. Completion itself was rebuilt for multi-core CPUs in August, in both editors, and in Visual Studio the list now appears almost instantly, most visibly in large projects. And when you can't remember where a class lives, type `\` and PHP Tools lists everything under that namespace and inserts the fully qualified name.

Docs: [completion][d-completion], [tooltips][d-tooltips], [PHPDoc][d-phpdoc].

## Mistakes, before you run them

Most production bugs are not clever. A closure gets called with one argument too few. A branch can never run because the condition above it already ruled it out. PHP Tools builds an index of everything in the workspace, infers variable types and runs its checks incrementally while you type, so you see these before you run anything.

```php
$total = fn(int $a, int $b): int => $a + $b;

echo $total(1);
```

Parameter validation for closures and indirect calls, as in `$total(1)` above, arrived in January in VS Code and in April in Visual Studio. Since November, VS Code also checks for conditions that always evaluate to false. Code that can never run is now dimmed as a whole block, in both editors, and VS Code dims unused class methods, constants and properties too. In Visual Studio, new checks cover callable syntax and calls through `__invoke()`.

The checks keep getting more specific. Since June, VS Code validates string callbacks, checks the visibility of properties you set from outside a class, and underlines the exact line of a badly indented HEREDOC. Since October it also reports generic type mismatches and deprecated constants and enums. Analysis survives code that doesn't parse yet, too: an error-tolerant parser, improved in both editors this year, keeps IntelliSense and diagnostics running while you are mid-edit.

![The VS Code Problems window listing PHP diagnostics, such as PHP0413 unknown class and PHP0433 case label already handled, in a WordPress project](https://docs.devsense.com/vscode/imgs/problems-window.png)

VS Code analyses the files you have open by default; checking the entire workspace is a Premium feature. Visual Studio reports constructs that don't exist in your project's PHP version as errors. And when a diagnostic doesn't suit your codebase, you can change its severity or suppress it in `.editorconfig`, `settings.json` or a PHPDoc tag.

Docs: [problems in VS Code][d-problems], [code validation in Visual Studio][d-validation].

## Find your way, then change it safely

Say you need to change a method that half the codebase touches. Before you rename anything, you want to know who uses it. Find All References answers that, and it has learned to read strings. Since June, VS Code finds a WordPress hook by its name wherever the name appears as a string. Since January, references, navigation and rename also follow strings such as `new ReflectionMethod(Order::class, 'refund')`. Visual Studio resolves names in strings as well: from April, Ctrl+Click on `"show"` goes to the method, and from October it navigates from string literals to the classes and methods they name.

When a name can mean more than one thing, hover and navigation in VS Code now show every candidate, whether it comes from a stub, a helper or an overload. CodeLens above a constructor counts the `new` calls that reach it, and it now covers property hooks. In Visual Studio you can also navigate into Composer packages and PHAR archives.

![Find All References for site_id in a WordPress project: a peek view with 21 references grouped by file](https://docs.devsense.com/vscode/imgs/find-all-refs.gif)

When you need the bigger picture, VS Code has two more views. Call Hierarchy, new in September, lists incoming and outgoing calls from the context menu. Type Hierarchy, new in March, walks classes, interfaces and traits.

Then comes the change itself. Since August, rename in VS Code is free for everyone, with no limits, and it works better in Laravel. Visual Studio's rename now handles names in quotes and references inside grouped `use` statements. Promoting a field to a constructor property is a code action in VS Code since September, and in Visual Studio since October, where it keeps attributes. VS Code can also extract an interface, and offers a quick fix for symbols marked `#[Deprecated(replacement: ...)]`. The light bulb has learned small things too: add a missing parameter type hint, remove an unnecessary spread, replace `clone` with `clone with`, all in both editors, and implement abstract members, now properties included.

## It speaks your framework

Frameworks hide meaning in strings and conventions: a route name, a translation id, a hook name. An editor that only sees PHP has nothing to complete there. PHP Tools reads the conventions.

In a Laravel Blade view, type `<x-` and your components appear, with their attributes. Directives complete, the PHP inside them gets the full editor, and Livewire actions complete too, down to `View::layout()` and `title()`. Routes get the same treatment: controller actions complete, and Spatie's named routes are navigable. Laravel's `Storage::fake` and Pest's `actingAs()` are supported too.

![Blade component completion in VS Code: typing x- in a Blade view lists the available components, such as x-dynamic-component and x-filament-actions](https://docs.devsense.com/vscode/imgs/blade-components.gif)

This year VS Code learned Folio route names and route parameters, and Blade's kebab-case and shorthand component attributes. In Visual Studio the work went into Eloquent: relationship properties, generic relationship types, factories and view types, plus the right types from `resolve()`, `App::makeWith()` and `Request::user()`.

Symfony support came to VS Code late in the year. `services.yaml` completes services, and translation ids complete, navigate and preview in English. Attribute routes are navigable, and service and route parameters complete as well. Doctrine's magic finders complete their property names, and `mappedBy` values are navigable.

WordPress developers get hook names with their documentation as they type `add_filter(`, navigation and references for hooks, and completion for your own actions and filters, without WordPress core in the workspace. VS Code has had this since spring; Visual Studio added hook discovery and navigation in the September update.

Visual Studio documents Twig support. In December VS Code got it too: highlighting, comments, brackets, folding, basic diagnostics and experimental variable completion in `.twig` files. In Symfony projects, Twig template parameters complete too.

Docs: [Laravel][d-laravel], [WordPress][d-wordpress].

## Formatting your team agrees on

Formatting is easy to agree on and hard to keep agreed. Someone's editor reflows a file, the diff lights up, and the review turns into a conversation about whitespace. PHP Tools reads `.editorconfig` (in VS Code it takes priority over `settings.json`), and since August both editors also understand IntelliJ's `ij_php_*` directives, so a team file can drive both. The presets, PSR-12 by default, plus PER, Laravel, WordPress, Drupal and others, are free. Run the formatter on save, on paste or as you type `;` and `}`; in VS Code it wraps attributes the PSR-12 way by default, and Visual Studio's October update cleaned up blank lines around declarations with attributes and indentation in arrow functions and `match`.

![Format Document on a fibb() function in VS Code: before, uneven spacing; after, normalized spacing and braces](https://docs.devsense.com/vscode/imgs/format-document.gif)

VS Code has a new formatter this year. It changes only what it needs to and never changes what your code does. It also formats the HTML, CSS and JavaScript inside `.php`, Blade and Twig files, and Format Selection works in those mixed files. Seven new settings cover things such as the casing of keywords, magic constants and casts. And when you have a hand-aligned table you'd rather keep, fence it off:

```php
// @formatter:off
$matrix = [
    [1, 0, 0],
    [0, 1, 0],
    [0, 0, 1],
];
// @formatter:on
```

Docs: [formatting][d-formatting], [code styles][d-codestyles].

## When it runs: debug, test, measure

You set a breakpoint, Xdebug stops on it, and the question is what `$request` and `$key` hold right now. In VS Code the values appear inline, next to the lines that produced them.

![Debug adornments in VS Code: values such as $request and $key shown inline beside the lines of a Laravel method while stopped in the debugger](https://docs.devsense.com/vscode/debug/img/debug-php-inlines.png)

This year VS Code started showing a function's return value after Step Out, displaying Xdebug virtual exceptions with clickable stack traces (Xdebug 3.5 and later), and warning when a server path matches no `pathMapping` rule. Breakpoints don't have to stop you: make them conditional, count hits, or log a message to the Debug Console and keep running. You can break on exceptions, warnings or notices, or only on uncaught exceptions. Launch profiles start the built-in server, run the current script in the console, or just listen for Xdebug. It debugs in Docker, over WSL, SSH or a container, and a DBGp proxy lets several developers share one machine. Visual Studio brings Watch, Autos, Locals, the Immediate Window and DataTips.

Tests live in the same loop. VS Code's Test Explorer runs, debugs, profiles and measures coverage for PHPUnit, ParaTest and Pest; Visual Studio organizes PHPUnit tests by project, group or suite from `phpunit.xml`. In 2026 completion arrived inside `#[DataProvider()]` in both editors, and in VS Code for Pest's high-order tests.

When something is slow, profile it. VS Code shows call times, callers and callees, and highlights hot paths in the editor, and you can profile a test run. Visual Studio has a profiling window with a timeline, call graph and memory allocations.

Composer sits next to all this. In projects such as Drupal, packages outside `vendor` used to be indexed twice; since January they aren't, which saves memory and CPU. In VS Code, `composer.json` completes package names and versions from Packagist. In Visual Studio, a dependencies tree under the project's Dependencies node lets you inspect, update or remove packages.

Docs: [debugging in VS Code][d-debug], [Test Explorer][d-test], [profiling][d-profile].

## Your AI agent, with a PHP brain

Ask an agent which methods call `calculateTotal()`, which classes implement `PaymentGateway`, or where a route named `checkout` is used, and it reads files and guesses. In a large codebase, guessing is where the wrong answers come from.

Your agent still does its own job, writing and changing code. What changes is how it finds its footing. Since September, PHP Tools for VS Code includes an MCP server, so instead of opening a dozen files to see which class a call lands on, an agent such as Claude can ask once. The server exposes the language server's understanding of your project as tools, skills and context: symbols and where they are, references, call analysis, and the problems in a file. The answers come from the analysis you already use in the editor, not from reading files and guessing.

It works in VS Code and in editors built on it that support MCP server extensions, such as Cursor, Windsurf and Trae, and you can wire it into Antigravity by hand. In October, Codex compatibility and more tools followed. If you would rather not confirm every call, you can let agents run the tools without approval, and the server has settings to switch it on or off and to change its port.

Other editors get the same thing through `devsense-php-ls`, the standalone language server, which includes the MCP server, and a standalone `devsense-php-mcp` is available as well.

Docs: [MCP server][d-mcp].

## One engine, every editor

You probably don't live in one editor. PHP Tools is built on a shared language-server architecture, so the same core PHP analysis serves each of them, though features differ by editor, as you have seen above.

Visual Studio, Community edition included, has its own extension, and so does VS Code, which also runs in its forks, Cursor, VSCodium and Google Antigravity, and in the browser on vscode.dev and github.dev with some limits. Zed, Neovim and Sublime Text each have a documented setup, and Premium features need a license key there. Any other editor that speaks LSP can use `devsense-php-ls`, and `phpy` analyzes and formats PHP files from a terminal.

Visual Studio 2022 and 2026 are supported, and most of this year's improvements reached Visual Studio 2019 as well. On Alpine and other musl-based Linux, the VS Code installer works again and `devsense-php-ls` supports linux-musl.

Since November, the VS Code interface speaks Czech, German, Spanish, Japanese and Chinese. And on the language side, PHP Tools supports PHP 8.5 and 8.6 syntax, from the pipe operator and the `(void)` cast to partial function application; in VS Code, the default language level is now 8.6.

Docs: [other editors][d-other].

## 2026, month by month

Dates come from the [VS Code changelog][cl].

- January: Unused class members dimmed, and return values after Step Out ([update post][p01]).
- March: Type Hierarchy and Starred Suggestions ([update post][p03]).
- June: Find References for string values such as WordPress hooks, and Xdebug virtual exceptions ([update post][p06]).
- September: The MCP server and Call Hierarchy ([update post][p09]).
- October and November: Codex compatibility and closure inference in `array_map()`, then Doctrine support and the check for conditions that are always false ([changelog][cl]).
- December: Symfony services and translation ids, and Twig in VS Code ([changelog][cl]).

Visual Studio followed its own releases: [April][vs89] brought Starred Suggestions, [August][vs90] the rebuilt completion and the Composer tree, and [October][vs91] the constructor promotion action.

## Try it

Install PHP Tools for [VS Code][install-code] (also on [open-vsx][open-vsx]) or for [Visual Studio][install-vs]. In VS Code, run `PHP Tools: Begin Free Trial`; in Visual Studio the 30-day trial starts on its own. It unlocks every Premium feature, among them whole-workspace analysis, Starred Suggestions and the customizable formatter. Code style presets, and rename in VS Code, stay free. Licenses and plans are on the [pricing][pricing] page.

Questions and bug reports go to the [community forum][forum]. Thank you to everyone who sent feedback this year.

[cl]: https://marketplace.visualstudio.com/items/DEVSENSE.phptools-vscode/changelog
[p01]: vscode-updates-2026-01.md
[p03]: vscode-updates-2026-03.md
[p06]: vscode-updates-2026-06.md
[p09]: vscode-updates-2026-09.md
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
