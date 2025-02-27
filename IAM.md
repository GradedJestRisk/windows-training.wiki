# Identity and Authorization management 

## Check if user has administrator privileges

```text
net session
```

You get :
- `Access is denied.` : unprivileged
- `There are no entries in the list.` : privileged

[Source](https://stackoverflow.com/questions/7985755/how-to-detect-if-cmd-is-running-as-administrator-has-elevated-privileges)