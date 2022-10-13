If you want to use Neovim for some (or all) of the editor alternatives, use the following commands:
```bash
sudo update-alternatives --install /usr/bin/vi vi /usr/bin/nvim 60
sudo update-alternatives --config vi
sudo update-alternatives --install /usr/bin/vim vim /usr/bin/nvim 60
sudo update-alternatives --config vim
sudo update-alternatives --install /usr/bin/editor editor /usr/bin/nvim 60
sudo update-alternatives --config editor
```

or

In `~/.bashrc`:
```bash
alias vim='nvim'
export EDITOR='nvim'
```

※ NOTE: However, some special interfaces, like `view` for `nvim -R`, are not supported. See [neovim/#1646](https://github.com/neovim/neovim/issues/1646) & [neovim/#2008](https://github.com/neovim/neovim/pull/2008) for more info.