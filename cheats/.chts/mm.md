# Featured keymaps
<ldr>fh    -- fuzzy srch help topics
<ldr>e`iokmp`  -- open one of config files
<ldr>ff     -- fuzzy picker
<ldr>ed     -- file explorer
`[b` `]b` or  <ldr>fb   -- buffer nav

# EC-suggested help topics
`:h notation`
`:h key-notation`
`:h vim-modes`
`:h mode-switching`
`:h windows-intro`
`:h vimtutor`
`:h lua-concepts`
`:h lua-guide`
`:h MiniMisc.safely()`


# vim-pack help topics
`:h vim.pack-examples`    -- usage
`:h vim.pack-lockfile`     -- lockfile info
`:h vim.pack-events`      -- available events
`:h vim.pack.update()`     -- more details



# vim.pack
`vim.pack.add({ ... })`     -- in config
`:lua vim.pack.update()`      -- all plugins
`:lua vim.pack.del({ ... })`   -- for config



# Misc
_G.Config = {}   -- config table - pass data between scripts
new_autocmd     -- function; gr augroup
on_packchanged  -- function for plugin installation hooks


# Updating MiniMax (closest approach)
git -C ./MiniMax pull  -- pull updates to cloned repo
NVIM_APPNAME=nvim-mm nvim -l ./MiniMax/setup.lua  -- rerun install scripts
-- use messages about backed up files
-- examine 'MiniMax-backup' directory with conflicting files.
-- recover; delete

# init.lua observations
-- pack.add mini.nvim to get mini.misc
-- that gives safely helpers for config priorities
