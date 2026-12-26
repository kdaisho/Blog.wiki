How to format `.php` files that mix PHP and HTML in Neovim (LazyVim), without adding a `package.json` to every PHP project.

## Why it isn't as simple as JS
- Prettier has no built-in PHP parser. It needs [@prettier/plugin-php](https://github.com/prettier/plugin-php).
- The plugin only formats the PHP. HTML, CSS and JS outside `<?php ?>` are left as they are.
- Neovim's `=` doesn't help either. Its PHP indenter skips the HTML.

So we run two formatters in a row: prettier for the PHP, then [js-beautify](https://github.com/beautifier/js-beautify) for the rest.

### Requirements:
- Node.js / npm
- LazyVim (it uses [conform.nvim](https://github.com/stevearc/conform.nvim) for formatting)

## 1. Install the tools in one shared folder

```sh
npm install --prefix ~/.local/share/prettier-php prettier @prettier/plugin-php js-beautify
```

## 2. Configure conform
Create `~/.config/nvim/lua/plugins/php.lua`:

```lua
local dir = vim.fn.expand("~/.local/share/prettier-php/node_modules")

return {
  {
    "stevearc/conform.nvim",
    opts = {
      formatters_by_ft = {
        php = { "prettier", "php_html" },
      },
      formatters = {
        prettier = {
          command = dir .. "/.bin/prettier",
          prepend_args = { "--plugin=" .. dir .. "/@prettier/plugin-php/src/index.mjs" },
        },
        -- prettier's PHP plugin leaves HTML untouched, so indent it in a second pass
        php_html = {
          command = dir .. "/.bin/js-beautify",
          args = { "--type", "html", "-s", "2", "-w", "0", "--indent-scripts", "keep", "--max-preserve-newlines", "2", "-f", "-" },
        },
      },
    },
  },
}
```

Restart Neovim.

## 3. Add a `.prettierrc` to the project

```json
{
  "overrides": [
    {
      "files": "*.php",
      "options": {
        "parser": "php",
        "tabWidth": 4,
        "printWidth": 120,
        "singleQuote": true,
        "braceStyle": "per-cs"
      }
    }
  ]
}
```

- Don't add `"plugins": ["@prettier/plugin-php"]`. Prettier would look for it in the project and fail with `Cannot find package`. Conform already passes the plugin's path.
- With the default `printWidth` of 80, short tags like `<?= htmlspecialchars($name) ?>` get split over three lines. 120 avoids most of that.

## Usage
- `<leader>cf` formats the file.
- `<leader>uf` toggles format on save.

## Troubleshooting
- `:ConformInfo` shows which formatters are available for the current file.
- **"Formatters unavailable for php file"**: check that the names under `formatters` match the ones in `formatters_by_ft`. I had `pretter` instead of `prettier`, and conform didn't warn about the unknown name.

## Limitations
- js-beautify doesn't understand PHP. A tag opened in one `if` branch and closed in another may be indented oddly.
- The two formatters can disagree slightly, so a second run may still change a few lines.
- The setup lives on my machine. For a team project, put prettier and the plugin in the project's `package.json` instead.
