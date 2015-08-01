# How to win at grep - with vim-grepper

### Installation

Use [your favourite Vim plugin manager](https://github.com/junegunn/vim-plug) to install `vim-grepper`:

vimrc:
```vim
call plug#begin('~/.vim/bundle')
  Plug 'mhinz/vim-grepper'
call plug#end()
```

Afterwards reload your vimrc with `:so %`, then kick off the actual installation with `:PlugInstall`. 

### Minimal configuration

Now we need to set up the mappings for `vim-grepper`, as it doesn't come with any predefined mappings. "Why?", you ask? Because there's no right mapping. Use whatever you like. Personally I like these:

```vim
nmap <leader>g <plug>(Grepper)
xmap <leader>g <plug>(Grepper)
cmap <leader>g <plug>(GrepperNext)
nmap gs        <plug>(GrepperMotion)
xmap gs        <plug>(GrepperMotion)
```

If you don't understand these mappings, no worries, I'll guide you through it. This is all the configuration you need for starters. Restart Vim for getting `vim-grepper` recognized as a new plugin.

### First steps

We mapped `<plug>(Grepper)` to `<leader>g>` for normal and visual mode, so let's try it!

Just hitting `<leader>g` will bring up the search prompt. The prompt itself will be set to the current grep tool, by default this is `git grep -n` (if `git` is installed, that is).

But what if you're not in a git repo? Just also mapped `<plug>(GrepperNext)` to `<leader>g` which simply switches to the next detected grep tool and is only active during the search prompt.

After you entered your search term, hit `<cr>` to start the search.

__NOTE__: Opposed to Neovim, you won't be able to do anything in Vim while the grep tool is running, because Vim is inherently single-threaded.

When the grep tool finished running, the results will be put into the quickfix list. By default the quickfix window opens automatically and the cursor jumps to that window. If you don't like this, I'll explain how to change that behaviour later. Play around with `:cnext`, `:cprevious`, `:cclose`, `:copen` and so on to navigate the quickfix list. (For learning all about quickfix navigation, read `:h quickfix`.)

If you hit `<leader>g` in visual mode, the search term will be populated with the current visual selection. Try it!

Well done!

### The operator

Vim has this incredibly cool feature called "text objects". Before going any further, please read `:h text-objects`, if you haven't done so far. It will change your Vim life.

For selecting text objects, you need an operator and a motion. Default operators you should know are `c` for "changing" or `d` for deleting etc. Motions define the scope of the operator. E.g. `iw` basically means "select word under prompt" or `i"` means "select everything between double quotes on this line". Thus `diw` deletes the current word and `ci"` removes everything between parentheses and puts you into insert mode.

`vim-grepper` also defines an operator that we mapped as `<plug>(GrepperMotion)` to `gs`. And yes, it should have been called `<plug>(GrepperOperator)` instead, but that's another story.. Anyway, try it out!
`gsiw` will open the search prompt and populate the search term with the current word.

This is nice when you're browsing a codebase and want to lookup all occurences of a certain error message or so. Motions are powerful, be creative!