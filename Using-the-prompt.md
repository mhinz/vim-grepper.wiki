Use `:Grepper` to fire up a prompt.

- <kbd>CR</kbd>: Start searching using the current query.
- <kbd>Esc</kbd>: Close the prompt without searching. Using <kbd>Ctrl</kbd>+<kbd>c</kbd> works as well.
- <kbd>Tab</kbd>: Cycle through the list of available grep tools, even if you already entered your query. You can also change that key. If you use a mapping for `:Grepper`, you can even use the same keys for them:

  ```vim
  nnoremap <leader>g :Grepper<cr>
  let g:grepper = { 'next_tool': '<leader>g' }
  ```

  After remapping, <kbd>Tab</kbd> does a simple file completion instead.
- <kbd>Ctrl</kbd>+<kbd>f</kbd>: Open the command-line window. This is a Vim feature. See `:h cmdline-window`. It gives you a list of recent searches, putting you on an empty line. Use <kbd>Ctrl</kbd>+<kbd>c</kbd> to quit the cmdline window or navigate to another line and use <kbd>CR</kbd> to use it as query in the prompt.

Also see `:h grepper-mappings`.