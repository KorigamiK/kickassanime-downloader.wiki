# To get the kaa command as an alias on your linux/mac bash terminal

## Add this to your `.bashrc file`

```
alias kaa='f(){ pushd /home/Path/to/kickassanime-downloader/ > /dev/null && python3 cli.py "$@"; popd > /dev/null; unset -f f; }; f'
```