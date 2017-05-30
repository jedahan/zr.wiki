Welcome to the zr wiki!

# Benchmarks

On a 13" 2015 retina macbook pro, zsh 5.3.1, zr 0.4.4, the following `init_zr` takes 161/293ms (55%) of startup time for a fresh init.zsh. Once the init.zsh is created, loading time drops to 0.02/190ms (0.01%).

```zsh
[[ -v ZSH_PROF ]] && zmodload zsh/zprof

function init_zr {
  test -f ~/.zr/init.zsh && source $_ || {
    zr add zsh-users/prezto modules/git/alias.zsh    # sensible git aliases
    zr add zsh-users/prezto modules/history/init.zsh # sensible history settings
    zr add zsh-users/prezto modules/osx/init.zsh     # some osx shortcuts
    zr add junegunn/fzf shell/key-bindings.zsh       # fuzzy finder, try ^r, ^t, kill<tab>
    zr add zsh-users/zsh-autosuggestions             # suggest from history
    zr add zdharma/fast-syntax-highlighting          # commandline syntax highlighting
    zr add zsh-users/zsh-history-substring-search    # partial fuzzy history search
    zr add molovo/tipz                               # help remember aliases
    zr add changyuheng/zsh-interactive-cd            # fuzzy finding on tabcomplete for cd
    zr add frmendes/geometry                         # clean theme
    zr add jedahan/geometry-hydrate                  # remind you to hydrate
  }
}
```
This was tested with `env ZSH_PROF= zsh -ic zprof`

```shell
1)    1         161.36   161.36   55.27%    161.36   161.36   55.27%  init_zr
```