As can be seen [in the main repository README](https://github.com/beyond-all-reason/bar-lobby#mutliplayer), it is possible to customize the asset and state paths. This is helpful if you need to launch two different instances of the client and test a multi-client feature.

If you are doing this with any regularity, it may be useful to have a script that will assist with setting these. This page will hold examples of those scripts since they are not committed to the main repository.

Note; there is also a `start:multi [number]` script, which will launch the number of clients requested with separate `state` and `assets` default paths. The default is 2 clients.

# Powershell
- File: `.set_vars.ps1`
- Author: [Hectate](https://github.com/Hectate)
- License: [MIT](https://opensource.org/license/mit)

```powershell
# .set_vars.ps1
# Sets both BAR_STATE_PATH and BAR_ASSETS_PATH to append "-[string]" to easily allow multiple unique instances of bar-lobby running simultaneously.
# If no argument is provided, the vars will go to the bar-lobby defaults of "state" and "assets".
# Example; ".\.set_vars.ps1 2" will set "state-2" and "assets-2" as the env vars.
Param(
	[string]$Str
)
If (-Not $Str -eq '') {
	$env:BAR_STATE_PATH = "state-" + $Str
	$env:BAR_ASSETS_PATH = "assets-" + $Str
}
Else {
	$env:BAR_STATE_PATH = "state"
	$env:BAR_ASSETS_PATH = "assets"
}
Write-Host "Env Vars set to: $env:BAR_STATE_PATH and $env:BAR_ASSETS_PATH"
```