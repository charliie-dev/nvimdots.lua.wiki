## ERROR: Locale does not support UTF 8. Unicode characters may not display correctly.

To fix above error, put below lines in your `~/.bashrc`.
```bash
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```
[Reference](https://github.com/neovim/neovim/issues/1858#issuecomment-70811623)

## Set nvim as default editor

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

In `.bashrc`:

```bash
alias vim='nvim'
export EDITOR='nvim'
```
※ NOTE: However, some special interfaces, like `view` for `nvim -R`, are not supported. See [neovim/#1646](https://github.com/neovim/neovim/issues/1646) & [neovim/#2008](https://github.com/neovim/neovim/pull/2008) for more info.

## Check special characters in terminal emulators

- **Strikethrough**:
```sh
printf "\e[9mstrikethrough\e[0m"
```
Results:

![圖片](https://user-images.githubusercontent.com/32497323/202472187-a8f554d0-02a7-42d8-8210-c6943f35ae0c.png)

- **Undercurl**:
```sh
printf '\e[4:3mUnderlined\n'
```
Results:

![圖片](https://user-images.githubusercontent.com/32497323/202472546-365ac4bd-1b2e-4081-b226-0910864bf8ac.png)

- **Underline, Double underline, Undercurl, Underdot, Underdash**:
```sh
printf "\x1b[58:2::255:0:0m\x1b[4:1msingle\n\x1b[4:2mdouble\n\x1b[4:3mcurly\n\x1b[4:4mdotted\n\x1b[4:5mdashed\n\x1b[0m\n"
```
Results:

## Check special characters in `Tmux`:

Check your env variable of `$TERM` via: `echo $TERM`.

In some terminal emulators like **Alacritty**, `$TERM` should be `alacritty`. If it's **Kitty**, it will be `xterm-kitty`.
※ NOTE: Some terminal emulators like **Alacritty**, only have full special characters support on `macOS/Linux`. If you run it on `Windows`, it might have some issues, [ref](https://github.com/alacritty/alacritty/issues/6180).

Most of the time it should be `xterm-256color` or `tmux-256color`. If it's `screen-256color`, then most of the special characters won't display properly.

Recommendation: add this alias to your `.bashrc/.zshrc`: `alias tmux="TERM=tmux-256color /path/to/tmux -f ~/path/to/tmux.conf"`
