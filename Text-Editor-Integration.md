`trans` is a command-line program which can be easily integrated with any text editor. Below are some useful tips.

Feel free to add to the list if you have done amazing things integrating Translate Shell with your favorite editor. (Vim scripts, Emacs modes, Atom packages, Sublime Text plugins, or anything else!)

## GNU Emacs

### Front-end of Interactive Shell

You can, of course, use Emacs as a front-end of the [Interactive Translate Shell](https://github.com/soimort/translate-shell/wiki/REPL), in the same way you emulate your favorite shell with <kbd>M-x shell</kbd>. There is a shortcut for starting Emacs with an interactive Translate Shell session:

    $ trans -emacs

![](http://i.imgur.com/ASYkpn5.png)

### Translate on the Fly

When editing a text file, viewing the translation of a region is just one single command: (translating to Japanese, for example)

<kbd>M-| trans :ja</kbd>

### Minor Mode

There is a (really) simple minor mode for Emacs [google-translate-mode.el](https://github.com/soimort/translate-shell/raw/develop/google-translate-mode.el) which you may use as a starting point.

* <kbd>C-c -</kbd> Show translation of the current word in message buffer.
* <kbd>C-c =</kbd> View verbose translation of the current word in popup dialog.
* <kbd>C-c +</kbd> Insert translation of the current word after the current position.

## Vim

### Plugins
- [vim-translate](https://github.com/VincentCordobes/vim-translate) a tiny translate-shell wrapper for Vim.

<p>
<img  width="600" src="https://user-images.githubusercontent.com/7091110/39960996-7012d8fa-562d-11e8-9216-b604d43ad284.gif"></img>
</p>

- [translate-shell.vim](https://github.com/echuraev/translate-shell.vim) is a power and flexible plugin for translating text without leaving Vim. It provides a window that displays the translate of word under cursor, selected text or you can use "on fly" translation and translate inserted text.

![translate-shell.vim screencast](https://github.com/echuraev/translate-shell.vim/raw/master/doc/screencast.gif)

- [vim-translator](https://github.com/voldikss/vim-translator) is an asynchronous translating plugin for Vim/Neovim, it allows users to use multiple engines including `trans`

![](https://user-images.githubusercontent.com/20282795/75086162-f6e0a300-556b-11ea-9ae8-81e028379a17.png)

### Translate on the Fly

Add this line to your `~/.vimrc`: (translating to Japanese, for example)

    set keywordprg=trans\ :ja

Use <kbd>Shift-K</kbd> to view the translation of the word under the cursor.
