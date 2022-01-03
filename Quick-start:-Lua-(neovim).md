You just need to configure Conjure to enable tree-sitter support:
```lua
vim.g['conjure#extract#tree_sitter#enabled'] = true
```

After that, update your config, open a Lua buffer and you're good to go. 

However, keep in mind this client has constrains, just like the native Lua REPL do:

- Local variables won't be preserved from evaluation to evalutation. This behavior is the same as Lua's REPL. To overcome this, just use global variables when interacting with Conjure.

- Right now the code evaluation is blocking. This is constrained by neovim. Later there might be other clients implemented as a standalone REPL that provide this feature.

---

Also, it is recommended to use [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) for a better interact experince.

With this plugin, you can use shortcut keys to select, e.g. a function, and the send it to Conjure for evaluation. 