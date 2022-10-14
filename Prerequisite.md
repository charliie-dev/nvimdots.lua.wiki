## Neovim Providers

### TL;DR
Here's a [script](https://github.com/CharlesChiuGit/dotfiles/blob/d35ca13a4a2b1e7b5afc9e051eeb1905cbaacb44/install_scripts/nvim_setup_linux.sh#L74-L129) I wrote to install all the things you need for this nvim config. I install all things in `~/tools`, don't forget to add path to your `$PATH` in your `.bashrc`. For example: `export PATH="$PATH:$HOME/tools/nvim/bin"`

[Offical doc](https://neovim.io/doc/user/provider.html)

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

