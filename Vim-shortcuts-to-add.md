```json
"vim.insertModeKeyBindings": [
  {
    "before": ["j", "j"],
    "after": ["<Esc>"]
  }
],
"vim.normalModeKeyBindingsNonRecursive": [
  {
    "before": ["L"],
    "after": ["$"]
  },
  {
    "before": ["H"],
    "after": ["^"]
  },
  {
    "before": ["<leader>", "d"],
    "after": ["d", "d"]
  },
  {
    "before": ["<C-n>"],
    "commands": [":nohl"]
  },
  {
    "before": ["K"],
    "commands": ["lineBreakInsert"],
    "silent": true
  },
  {
    "before": ["j"],
    "after": ["g", "j"]
  },
  {
    "before": ["k"],
    "after": ["g", "k"]
  }
]
```