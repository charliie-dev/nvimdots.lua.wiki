## ERROR: Locale does not support UTF 8. Unicode characters may not display correctly.

To fix above error, put below lines in your `~/.bashrc`.
```bash
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
```
[Reference](https://github.com/neovim/neovim/issues/1858#issuecomment-70811623)