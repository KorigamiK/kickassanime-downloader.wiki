# To get the kaa command as an alias on your linux/mac bash terminal

## Add this to your `.bashrc file`

```
alias kaa='cur=`pwd` && cd /home/Path/to/kickassanime-downloader/ && python3 cli.py $@ && cd $cur'
```