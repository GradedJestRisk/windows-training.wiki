# WSL

## Features

Work:
- git, except global `.gitignore`
- [rupa/z](https://github.com/rupa/z/tree/master)
- pulling from GitHub

Don't work:
- snap
- pushing to Github using https authentication

## Default user

Edit configuration.
```shell
sudo vi /etc/swl.conf
```

Add entry.
```text
[user]
default=username
```

Restart in Powershell.
```shell
wsl --terminate Ubuntu
```

[Source](https://askubuntu.com/questions/816732/how-to-change-default-user-in-wsl-ubuntu-bash-on-windows-10)

## Access fs

From Windows explorer
```text
\\wsl$set visualbell
set t_vb=
```

From GitBash
```shell
cd //wsl.localhost/Ubuntu/home/$USERNAME
```

## Terminal

### Suppress error sound

Uncomment `set bell-style none`
```shell
sudo vi /etc/inputrc
```

In vi
````shell
vi ~/.vimrc
set visualbell
set t_vb=
````

[Source](https://stackoverflow.com/questions/36724209/disable-beep-in-wsl-terminal-on-windows-10)

## SSH

Start agent
```shell
eval `ssh-agent`
```

## jq

```
curl -L -o /usr/bin/jq.exe https://github.com/jqlang/jq/releases/latest/download/jq-win64.exe
```
https://stackoverflow.com/questions/53967693/how-to-run-jq-from-gitbash-in-windows
