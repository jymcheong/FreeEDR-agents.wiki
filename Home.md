Welcome to the FreeEDR-agents wiki!

# Standalone Mode
This mode of installation does not require backend. It provides standalone protection to the target Windows host!

```
start-process -verb runas -Filepath powershell -ArgumentList "-ExecutionPolicy Bypass", '-Command "$standAlone=1; $site=''https://raw.githubusercontent.com/jymcheong/FreeEDR-agents/main/install.ps1'';[scriptblock]::Create((New-Object System.Net.WebClient).DownloadString($site)).Invoke();pause;"'
```
1. Copy the WHOLE command (use the copy icon) above 

![](https://www.dropbox.com/s/87d1n6s54g6907l/Screenshot%202021-12-20%20at%201.42.51%20PM.png?raw=1) move your mouse towards that button & click once

2. Start a powershell session (press WinKey + R, type powershell)
3. Paste the command into powershell, press ENTER (you will need local admin rights)

# Full Mode
Please refer to https://github.com/jymcheong/FreeEDR#demo