# hisasann's dotfile[s]

![screenshot.png](assets%2Fscreenshot.png)

## Installation

A symbolic link to the file with a dot will be created in the $HOME directory.

**Warning: Please understand before executing the command.**

```
sh setup.sh
```

## Contents

* vim(Neovim)
  * [hisasann's neovim settings](https://github.com/hisasann/neovim)
* webstorm(IdeaVim)
* tmux
* git
* fish
* hammerspoon
* windows shell

## tmux

The prefix key is `Ctrl+t`.

| Key | Action |
|---|---|
| `prefix` `h` `j` `k` `l` | Move between panes |
| `prefix` `Ctrl+h` `Ctrl+j` `Ctrl+k` `Ctrl+l` | Resize the pane |
| `prefix` `e` | Close all other panes |
| `prefix` `o` | Open the current directory in Finder |
| `prefix` `r` | Reload `.tmux.conf` |
| `prefix` `[` | Copy mode: move like vim, `v` to start selecting, `y` to copy, `Ctrl+v` for a rectangle |
| Drag with the mouse | Copy to the macOS clipboard (`q` leaves copy mode) |
| Click a link | Open it in the browser |

Copied text goes to the macOS clipboard, so paste it with `Cmd+V`.
In a pane where an app uses the mouse (Neovim, Claude Code), select inside the app, or hold `Option` while dragging.

[hisasann/ide](https://github.com/hisasann/ide) splits tmux panes for coding, for example `ide h` for left and right.

## 🍟 Author

- [github/hisasann](https://github.com/hisasann)
- [twitter/hisasann](https://twitter.com/hisasann)

## 🥫 License

MIT © [hisasann (Yoshiyuki Hisamatsu)](https://github.com/hisasann)
