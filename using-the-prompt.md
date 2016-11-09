## Using the prompt

Use `:Grepper` to fire up a prompt.

- <kbd>Enter</kbd>: Start searching using the current query.
- <kbd>Esc</kbd>: Close the prompt without searching. Using <kbd>ctrl</kbd>+<kbd>c</kbd> works as well.
- <kbd>Tab</kbd>: Cycle through the list of available grep tools, even if you already entered your query. You can also change that key. If you use a mapping for `:Grepper`, you can even use the same keys for them:

  ```vim
  nnoremap <leader>g :Grepper<cr>
  let g:grepper = { 'next_tool': '<leader>g' }
  ```

  After remapping, <kbd>Tab</kbd> does a simple file completion instead.