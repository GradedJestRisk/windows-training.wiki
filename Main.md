# Main 

## Scripting

Set environnement variable
```shell
SET $VARIABLE_NAME="$VARIABLE_VALUE"
```

eg:
```
set JAVA_HOME="C:\Program Files\Java\jdk-10.0.1"
```

Set using another variable
```shell
SET $VARIABLE_NAME=%$ANOTHER_VARIABLE_NAME
```

eg:
```shell
SET PATH=%JAVA_HOME%\bin;%PATH%
```

Display environnement variable
```shell
ECHO %$VARIABLE_NAME
```

eg:
```shell
ECHO %JAVA_HOME
C:\Program Files\Java\jdk-10.0.1
```

## Startup

### Execute script

Access startup folder in explorer `shell:startup`

## Tools


Windows general-purose:

-   Copy/paste: Ditto & textify
-   Taskbar: 7+ (settings in HKEY\_CURRENT\_USER\\Software\\7 Taskbar
    Tweaker)

### Outlook 365


Search for content and send-to \`Content:foo AND To:GradedJestRisk\`

### Quick access


#### Remove OneDrive


Set Pinned to 0 in
`Computer\HKEY_CLASSES_ROOT\CLSID{018D5C66-4533-4307-9B53-224DE2ED1FE6}.`

#### Remove last


-   Folder options / General
-   Privacy: uncheck
-   Show recently used files in Quick Access
-   Show frequently used folders in Quick Access

## Firewall


Overview:

-   add exception
    `netsh advfirewall firewall add rule name="Allow `<APP>`" dir=in action=allow program="`<PATH_INCLUDING_EXE>`"`
-   open a specific port
    `netsh advfirewall firewall add rule name="`<RULE_NAME>` " dir=in action=allow protocol=TCP localport=`<PORT_NUMBER>
-   export `netsh advfirewall export "`<PATH_INCLUDING_WFW_FILE>`"`
