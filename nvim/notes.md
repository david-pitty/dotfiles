# Search and replace

## Fighting one eyed kirby  \(*.\)
`:%s/start-pattern\(.*\)end-pattern/\1`
- the fighting one eyed kirby is a capture group that is used as the replace value at the end
- start pattern is require, cannot be just star anything `.*`

## To Upper/Lowercase
`:%s/pattern/\U\0`
- Prefix regex capture group with \U or \L to change to upper or lower case

## Git grep
`vim.opt.grepprg = 'git grep -n'`
- Editor is currently configured to use git grep
- Use `:grep! pattern`. Exclamation mark avoids jumping to first match
- Use `:grep! -v pattern`. -v for inverse pattern search
- Results are available in quickfix window

## Case sensitive search
\C = case sensitive
\c = case insensitive (default due to ignore case)
`:grep! /test\C/ %`
- works in Vimgrep, slash search and substitude (`:%s`)

## Replace in quickfix
After a project search `grep! pattern`
Open the quickfix window `:copen`
Apply the replace
`:cdo s/pattern/replacement/g`

## Filter content in quickfix
Match pattern `:Cfilter /pattern/`
Use `!` to inverse search `:Cfilter! /pattern/`


# G commands
## Sequence of numbers
- set a bunch of 0s in a column
- block select them (shft+v or ctrl+v)
- press g, then Ctrl+A (remember in tmux it would be Ctrl+A followed by A again)
- creates a sequence of numbers


# Ctags
- install universal `scoop install extras/universal-ctags`
- from root of project run command `ctags -R source/.../*`
- `Ctrl+W+]` opens tag definition in a new window
- `Ctrl+X Ctrl+]` completes from tags file
- ref: https://www.youtube.com/watch?v=iNNcCo5djio


# Repeat previous command
Tip: to repeat command do `@:` (can hold Raise layer)


# Folds
zM fold all [Minimize]
zR unfold all [Restore]
zA toggle fold recursively
za toggle fold
zi enable/disable folds (toggle)


# Visual mode
When selecting a word, and doing substitution, use `\%V` as anchor tags
for the start and end of selection to avoid getting matches before search pattern.


# Minimal vim
https://www.youtube.com/watch?v=XA2WjJbmmoM

# Movement
## Move to next blank line
Use braces (`{` or `}`) to next text block

# Paste
Paste from register in normal mode: `"<register>p`
Paste from register in insert mode: `Ctrl-R + <register>`


# Diff Tool 
## Compare Folders
:DiffTool path/to/dir1/ path/to/dir2/

## Compare Files (from terminal)
nvim -d path/to/file1 path/to/file2


# TODO:
Look into fzf and integration https://www.youtube.com/watch?v=MvLQor1Ck3M
