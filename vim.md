## Insert mode

    <C-h> Delete back one character (backspace)
    <C-w> Delete back one word
    <C-u> Delete back to start of line

    <C-r>0 paste the text from default register
    <C-r><C-p>{register} inserts text literally and fixes any unintended indentation
    <C-r>=6*35<CR>

**zz** : redraws the screen with the current line in the middle of the window

## Visual mode

    o Go to other end of highlight
    vit select inner content of tag

    Vr- replace each char in line with -

Add **;** to the end of each line

    <C-v>jj$
    A;
    <Esc>

## Ex Commands

Command | Effect
--------|-------
:[range]delete [x]     | Delete specified lines [into register x]
:[range]yank [x]       | Yank specified lines [into register x]
:[line]put [x]         | Put the text from register x after the specified line
:[range]copy {address} | Copy the specified lines to below the line specified by {address}
:[range]move {address} | Move the specified lines to below the line specified by {address}
:[range]join           | Join the specified lines
:[range]normal {commands} | Execute Normal mode {commands} on each specified line
:[range]substitute/{pattern}/{string}/[flags] | Replace occurrences of {pattern} with {string} on each specified line
:[range]global/{pattern}/[cmd] | Execute the Ex command [cmd] on all specified lines where the {pattern} matches

### range

    :{start},{end}
    :/<html>/+1,/<\/html>/-1p
    :.,.+3p form current line to next 3 line


Symbol | Address
------|---------
1 | First line of the file
$ | Last line of the file
0 | Virtual line above first line of the file
. | Line where the cursor is placed
'm|  Line containing mark m
'<|  Start of visual selection
'>|  End of visual selection
% | The entire file (shorthand for :1,$ )

@: Repeating the last Ex command

    :'<,'>normal . For each line in the visual selection, execute the Normal mode . command
    :%normal i// comment all the lines


    <C-r><C-w> copy the word under the cursor

q: open command history

:read !{cmd} put the output into current buffer

:%!sort

Command | Effect
--------|-------
:shell | Start a shell (return to Vim by typing exit )
:!{cmd} | Execute {cmd} with the shell
:read !{cmd} | Execute {cmd} in the shell and insert its standard output below the cursor
:[range]write !{cmd} | Execute {cmd} in the shell with [range] lines as standard input
:[range]!{filter} | Filter the specified [range] through external program {filter}

### Move

```ge```: Backward to end of previous word

### Markdown

JamshedVesuna/vim-markdown-preview 中

plugin/vim-markdown-preview.vim L132

```
let chrome_wid = system("xdotool search --name vim-markdown-preview.html - " . g:vim_markdown_preview_browser . "'")
```

改为

```
let chrome_wid = system("xdotool search --name 'vim-markdown-preview.html - " . g:vim_markdown_preview_browser . "'")
```
