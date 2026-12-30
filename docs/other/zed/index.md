/*
Title: Zed Editor
Description: PHP Tools integration into Zed Editor.
*/

The [Zed editor](https://zed.dev/) is designed for high performance and AI-powered collaboration. The PHP Tools extension brings advanced features such as IntelliSense, diagnostics, code actions, quick fixes, and Laravel IDE support.

## Installing PHP Extension into Zed Editor

Go to `Zed` / `Extensions`, and install the extension `php`.

![zed extensions php](imgs/extensions-php-install.png)

Add the following to your Zed _settings_ to enable PHP Tools:

```json
"languages": {
  "PHP": {
    "language_servers": ["phptools", "!intelephense", "!phpactor", "!phpantom", "..."]
  }
}
```

## Optional: Enable Premium Features

Obtain a "Visual Studio Code" license or "All Bundle" license key at [Purchase Page](https://www.devsense.com/purchase).

Premium features in Zed include [code actions](../../vscode/code%20actions/overview.md) and [Starred Suggestions](../../vscode/ai/starred-suggestions.md) - local AI ranking that moves the most likely members to the top of the completion list and marks them with a star (★).

To activate the license, either add `"Your_License_Key"` into [`initialization_options`](https://zed.dev/docs/configuring-zed#lsp) setting:

```json
"lsp": {
    "phptools": {
      "initialization_options": {
        "0": "Your_License_Key"
      },
    }
}
```

Or set environment variable `DEVSENSE_PHP_LS_LICENSE`.

> For offline activation, and more options, please see _Activation_ section in https://www.npmjs.com/package/devsense-php-ls .

> To troubleshoot the activation, please open Zed's [_Command Palette_](https://zed.dev/docs/command-palette), and search for "language server logs". Then switch to "phptools" tab.

## Settings

Add any setting into the `"initialization_options"` section. For example:

```json
"lsp": {
    "phptools": {
      "initialization_options": {
        "php.stubs": ["*", "zip", "zlib", "pcntl", "com", "composer", "wordpress"],
        "php.workspace.includePath": "file:///Users/me/projects/php_stubs"
      }
    }
}
```

The list of settings can be found at [the configuration](../../vscode/configuration.md#configuration-options).