# SAP CAP CDS for Winc

Adds the SAP CAP CDS language (`.cds` files) to Winc:

- Syntax highlighting: keywords, built-in types, `@annotations`, strings, template strings with `${…}`, `![delimited]` identifiers and doc comments
- The CDS language server [`@sap/cds-lsp`](https://www.npmjs.com/package/@sap/cds-lsp): diagnostics, completion (including automatic `using` statements), hover, go to definition, find references, document and workspace symbols, folding, code actions and formatting
- `format-cds` as the formatter for **Format Document** and format on save
- Folding of consecutive `using` statements
- The CAP logo as the file icon for `.cds` files in the file tree, tabs, quick open and search results. It's the same icon VS Code shows, taken from SAP's CDS extension (`SAPSE.vscode-cds`, `media/cap-logo.svg`)

The plugin does not bundle the language server. Install it yourself.

## Requirements

`@sap/cds-lsp` 10.2 needs Node.js 24.16 or later.

### macOS with fnm

```sh
fnm install 24
fnm exec --using 24 npm install -g @sap/cds-lsp
```

`fnm default 24` also makes Node 24 the default in new shells.

fnm puts `node` on `PATH` through a temporary folder for each shell session, and Winc started from the Dock or Finder doesn't inherit your shell environment. `cds-lsp` starts with `#!/usr/bin/env node`, so it needs `node` on `PATH`. Do one of the following:

- Start Winc from a terminal: `winc .` or `winc --new-instance`
- Point Winc at the server with a fixed `PATH` in your user `config.json` (`~/Library/Application Support/winc/config.json`):

  ```json
  {
    "lsp": {
      "commands": {
        "cds": {
          "command": "/Users/<you>/.local/share/fnm/node-versions/v24.18.0/installation/bin/cds-lsp",
          "args": ["--stdio"],
          "env": { "PATH": "/Users/<you>/.local/share/fnm/node-versions/v24.18.0/installation/bin:/usr/bin:/bin" }
        }
      }
    }
  }
  ```

### Linux and Windows

Install Node.js 24 or later, then run `npm install -g @sap/cds-lsp`. Check that `cds-lsp` runs in a terminal.

If a project has `@sap/cds-lsp` in its own `node_modules`, Winc uses `node_modules/.bin/cds-lsp` first.

## Usage

1. Open a CAP project and a `.cds` file.
2. Turn on Settings → Modules → Language Servers, and enable the server for the project when Winc asks.
3. The status bar shows `cds-lsp` and the number of errors and warnings.

## Settings

The plugin starts `cds-lsp` with these defaults (sent as `initializationOptions`) to keep memory down:

| Setting | Default here | Why |
| --- | --- | --- |
| `cds.workspace.persistency.indexAllAfterStartup` | `false` | Skips compiling the whole workspace at startup (idle memory ~700 MB → ~170 MB on a large project) |
| `cds.workspace.compileFilesSeparately` | `true` | Compiles only the active file and its imports |
| `cds.workspaceValidationMode` | `ActiveEditorOnly` | Validates only the active editor |
| `cds.workspace.scanCsn` | `Off` | Doesn't scan CSN files |
| `cds.contributions.enablement.odata` | `false` | Turns off the OData annotation extension |

The trade-offs: workspace symbols and references cover only files compiled so far, and there is no annotation completion or hover.

To change them, set `lsp.servers["cds-lsp"].initializationOptions` in your user `config.json` or the project's `.winc/config.json`. Your values are merged over the plugin's. For example, to turn annotation support back on:

```json
{ "lsp": { "servers": { "cds-lsp": { "initializationOptions": { "cds": { "contributions": { "enablement": { "odata": true } } } } } } } }
```

cds-lsp applies the project's `.cds-lsp/.settings.json` after the editor's settings, so values in that file win over these defaults.

- Formatting options go in `.cdsprettier.json`. Run `format-cds --init` in the project root to create one with the default options.

## Known limitations

- Winc ignores capabilities that a server registers after startup, so semantic highlighting and file watching from `cds-lsp` may not be available. Highlighting comes from the plugin grammar.
- `cds-lsp` keeps about 250 MB more memory after each edit of a large service file, and only a restart frees it. No setting avoids this. If memory gets high, run **Restart Language Server**.
- After renaming or deleting `.cds` files, run **Restart Language Server** if references across files look stale.
- `rootMarkers` and `settingsSection` need Winc 0.3.1031-nightly.6 or later. Older versions ignore them with a warning.
- The `lsp.commands.cds` and `format.commands.cds` entries in the user `config.json` also need Winc 0.3.1031-nightly.6 or later. Winc 0.3.1030 drops entries for languages that come from plugins ("Unknown language “cds”").
- Fiori annotation support (`@sap/ux-cds-odata-language-server-extension`) is not set up.

## Development

```sh
winc plugin check plugins/cds
```

Load the folder in Settings → Plugins → Add Plugin → Load Development Plugin.
