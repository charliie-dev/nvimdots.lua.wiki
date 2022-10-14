## TL;DR
Here's some [bash scripts](https://github.com/CharlesChiuGit/dotfiles/tree/main/install_scripts) I wrote to install all the things you need for this nvim config, including **languages**, **packages**, **cli tools**, etc. 

For `Ubuntu` users, run the scripts in the following order:
```sh
sudo sh apt_install_linux.sh
bash language_managers_linux.sh
bash utility_linux.sh
bash nvim_setup_linux.sh

# If somethings goes wrong with installing PHP
sudo sh php_compile_fix.sh
```

I install most things in `~/tools`, don't forget to add path to your `$PATH` in your `.bashrc`. For example: `export PATH="$PATH:$HOME/tools/nvim/bin"`. Or just copy my [.bashrc](https://github.com/CharlesChiuGit/dotfiles/blob/main/Bash/.bashrc).

NOTE: Currently I run nvim on Ubuntu22.04(WSL), if there's any problem with macOS or other linux disros, please file an [issue](https://github.com/CharlesChiuGit/nvimdots/issues) or a [discussion post](https://github.com/CharlesChiuGit/nvimdots/discussions).

## SSH key configuration for github

1. [Add your ssh key to github account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account).
2. Configure your ssh key, add follow content to `~/.ssh/config`
```
Host github
    Hostname github.com
    User git
    IdentityFile ~/.ssh/id_rsa.pub # your SSH public key file
```


## Neovim Providers

Python support:
```bash
sudo apt install python3-neovim
sudo apt install python3-dev python3-pip
pip3 install pynvim
pip3 install --upgrade pynvim
```

Node support:
```bash
npm install neovim --location=global
```

Perl support:
```bash
cpanm -n Neovim::Ext
cpanm -n App::cpanminus
```

Ruby support
```bash
gem install neovim
```
## Plugin dependency

##### C/Cpp/Rust debugger
```sh
sudo apt install lldb
```

##### Latex packages
```sh
sudo apt install latexmk texlive-fonts-extra texlive-fonts-recommended texlive-latex-extra --no-install-recommends
```

##### [markdown-preview.nvim](https://github.com/iamcco/markdown-preview.nvim)
```sh
npm install tslib --location=gloabal
```

##### [sqlite.lua](https://github.com/kkharji/sqlite.lu)
```sh
sudo apt install sqlite3 libsqlite3-dev
luarocks install sqlite
luarocks install luv
```




