# Scoop

[Reference](https://scoop.sh/)

[Why Scoop over Chocolatey ?](https://github.com/ScoopInstaller/Scoop/wiki/Chocolatey-and-Winget-Comparison)

Works in Git Bash

## Install
Open a powershell
```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

Test
```
scoop install aria2
```

If it fails, set [the proxy](https://github.com/ScoopInstaller/Scoop/wiki/Using-Scoop-behind-a-proxy)
```
scoop config proxy currentuser@http://proxy:8080
scoop config rm proxy
```

## Handful

General
* check installed apps `scoop list`
* check if <APP> available and get buckets : `scoop search <APP> `
* add bucket (if not already added): `scoop bucket add extras `
* update : `scoop update`
* debug `scoop config debug $true`

Application
* install : `scoop install $APPLICATION`
* update : `scoop update $APPLICATION`
* uninstall <APP> : `scoop uninstall $APPLICATION`

## Repositories
Main in `$HOME/scoop/apps/`

## Java
```
scoop bucket add java
scoop install openjdk
java -version
```