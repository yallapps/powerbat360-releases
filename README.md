# PowerBat360 — Downloads

Windows downloads for **PowerBat360**, a battery and energy coach for Windows PCs: see what drains your battery, estimate the time left based on the apps you run, and optimize your PC in one click.

## Which file should I download?

| PC | File |
|---|---|
| Most PCs (Intel or AMD) | `powerbat360-win-x64.exe` |
| ARM PCs (Snapdragon X, some Surface) | `powerbat360-win-arm64.exe` |

Latest version: [Releases](https://github.com/yallapps/powerbat360-releases/releases/latest)

Requires Windows 10 (1809) or Windows 11. Nothing to install: download the `.exe` and run it. .NET is included.

## Windows warning

The app is not code-signed yet. Windows SmartScreen may show "Windows protected your PC": click **More info**, then **Run anyway**. On PCs with Smart App Control turned on, Windows may block the app until signed builds are available.

## Verify your download

Every release includes `SHA256SUMS.txt`. In PowerShell:

```
Get-FileHash .\powerbat360-win-x64.exe -Algorithm SHA256
```

More apps: https://yallapps.github.io
