## Example configuration

```vim
nnoremap <leader>g :Grepper -tool git<cr>
nnoremap <leader>G :Grepper -tool ag<cr>

nmap gs <plug>(GrepperOperator)
xmap gs <plug>(GrepperOperator)

let g:grepper = {}
let g:grepper.tools = ['git', 'ag', 'rg']
let g:grepper.jump = 1
let g:grepper.next_tool = '<leader>g'
let g:grepper.simple_prompt = 1
let g:grepper.quickfix = 0
```

## Example mappings

Start searching the word under the cursor:

```vim
nnoremap <leader>* :Grepper -tool ag -cword -noprompt<cr>
```