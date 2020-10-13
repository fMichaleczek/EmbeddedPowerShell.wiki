## Requirements:
* any OS supported by PowerShell (tested on Windows 10 + WSL2 Ubuntu 18.04 )
* PowerShell 7 installed

## Steps:

```
# Download EmbeddedPowerShell
git clone --recursive --quiet https://github.com/fMichaleczek/EmbeddedPowerShell.git

# Download Microsoft Management Infrastructure source code
git clone --recursive --quiet https://github.com/PowerShell/MMI.git EmbeddedPowerShell/demos/Blazor/Microsoft.Management.Infrastructure

# Windows > Additional Step : Force MSBuild property IsWindows to false
$propsPath = 'EmbeddedPowerShell/PowerShell.Common.props'
(Get-Content -Path $propsPath) -replace '</HighEntropyVA>', '</HighEntropyVA><IsWindows>false</IsWindows>' | Set-Content -Path $propsPath

# Build PowerShell
cd EmbeddedPowerShell
Import-Module Build.psm1
Start-PSBootstrap
Start-PSBuild

# Run PowerShell Blazor WebAssembly
cd demos/Blazor/powershell-blazor-wasm-demo
dotnet run
```
