# Git bash

## Install


It should be installed there
`C:\Users\$USER\AppData\Local\Programs\Git`

## fzf

Install fzf using scoop
```
scoop install fzf
```

Add to `.bashrc`
```
eval "$(fzf --bash)"
```

Test with Ctrl+R
```
git
```

## z

Download [shell script](https://github.com/rupa/z/blob/master/z.sh)

Add to `.bashrc`
```
source ~/z.sh
```

Test
```
z
```

## Autocomplete (autosuggestions)

https://github.com/zsh-users/zsh-autosuggestions

## zsh

https://dominikrys.com/posts/zsh-in-git-bash-on-windows/

https://gist.github.com/glenkusuma/7d7df65a89e485ec2f4690fdc88fffd6

Install oh-my-zsh
```
https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh
chmod +x install.sh
./install.zsh
```

