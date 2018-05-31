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