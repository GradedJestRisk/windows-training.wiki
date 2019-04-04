Package manager, see [https://0install.de/about/product-comparison/ here]

= Install =
Steps:
* start Powershell CLI with adminstrator rights
* run <code> Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1')) </code>
* type <code> choco </code>, you'll get <code> Chocolatey v0.10.13 </code>
* type <code> choco feature enable -n allowGlobalConfirmation </code>
* enable auto-upgrade (schedule task) <code> choco install choco-upgrade-all-at-startup </code>
 
= General =

Handful:
* search for available app:<code> choco search <APPLICATION_NAME> </code>
* install app <code> choco install <APPLICATION_NAME> </code>
* upgrade app <code> choco upgrade <APPLICATION_NAME> </code>
* upgrade all apps <code> choco upgrade all -y </code>
* uninstall app <code> choco uninstall <APPLICATION_NAME> </code>
