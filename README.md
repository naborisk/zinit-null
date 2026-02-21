A empty repository for zinit hook hacks

e.g.
```sh
zinit light-mode for \
atload'
    if test -e $HOME/.local/bin/mise; then
      eval "$($HOME/.local/bin/mise activate zsh)"
    elif command -v mise > /dev/null; then
      eval "$(mise activate zsh)"
    fi
  ' \
    naborisk/zinit-null
```
