* Author: Hectate
* License: MIT
* Target: Powershell

```pwsh
# .content.ps1
# Launches one client with a chosen edition and singleplayer content roots, using "npm run start:multi 1".
# The BAR_EDITION, BAR_CONTENT_PATH and BAR_CUSTOM_CONTENT_PATH vars are set only for the launch and restored
# afterwards, so nothing leaks into the session.
#
# Presets:
#   .\.content.ps1 free           Free build, no content. Official shows "not in this edition".
#   .\.content.ps1 free-custom    Free build with both roots set. Official is still refused; custom loads.
#   .\.content.ps1 steam-empty    Steam build, no content. Official shows "No content found".
#   .\.content.ps1 steam          Steam build, official content only.
#   .\.content.ps1 steam-both     Steam build, official and custom content.
#   .\.content.ps1 steam-broken   Steam build, official content plus content-broken as custom (problems list).
#
# Custom combinations: -Edition steam|standalone, -Official and -Custom take a fixture folder name under
# tests\fixtures (e.g. content, content-custom, content-broken) or any path.
#   .\.content.ps1 -Edition steam -Official D:\some\content-repo
#
# Add -NoLaunch to only print what would be set. Add -Instance <n> to launch more than one client.
Param(
	[ValidateSet("free", "free-custom", "steam-empty", "steam", "steam-both", "steam-broken", "")]
	[string]$Preset = "",
	[ValidateSet("steam", "standalone", "")]
	[string]$Edition = "",
	[string]$Official = "",
	[string]$Custom = "",
	[int]$Instance = 1,
	[switch]$NoLaunch
)

$presets = @{
	"free"         = @{ Edition = "standalone"; Official = ""; Custom = "" }
	"free-custom"  = @{ Edition = "standalone"; Official = "content"; Custom = "content-custom" }
	"steam-empty"  = @{ Edition = "steam"; Official = ""; Custom = "" }
	"steam"        = @{ Edition = "steam"; Official = "content"; Custom = "" }
	"steam-both"   = @{ Edition = "steam"; Official = "content"; Custom = "content-custom" }
	"steam-broken" = @{ Edition = "steam"; Official = "content"; Custom = "content-broken" }
}

If ($Preset -ne "") {
	$chosen = $presets[$Preset]
	# Explicit parameters win over the preset.
	If ($Edition -eq "") { $Edition = $chosen.Edition }
	If ($Official -eq "") { $Official = $chosen.Official }
	If ($Custom -eq "") { $Custom = $chosen.Custom }
}

# A bare fixture name is looked up in tests\fixtures; anything else is taken as a path.
Function Resolve-ContentPath([string]$Value) {
	If ($Value -eq "") { Return "" }
	$fixture = Join-Path $PSScriptRoot "tests\fixtures\$Value"
	If (Test-Path $fixture -PathType Container) { Return (Resolve-Path $fixture).Path }
	If (Test-Path $Value -PathType Container) { Return (Resolve-Path $Value).Path }
	Throw "Content folder not found: $Value (looked in $fixture and as a path)"
}

$vars = [ordered]@{
	BAR_EDITION             = $Edition
	BAR_CONTENT_PATH        = Resolve-ContentPath $Official
	BAR_CUSTOM_CONTENT_PATH = Resolve-ContentPath $Custom
}

Write-Host "Content launch settings:"
ForEach ($name in $vars.Keys) {
	$shown = If ($vars[$name] -eq "") { "(unset)" } Else { $vars[$name] }
	Write-Host ("  {0,-24} {1}" -f $name, $shown)
}
If ($Edition -ne "steam" -and $vars.BAR_CONTENT_PATH -ne "") {
	Write-Host "  Note: official content is only read on a steam edition, so BAR_CONTENT_PATH has no effect here."
}
ForEach ($name in $vars.Keys) {
	If ([Environment]::GetEnvironmentVariable($name, "User") -or [Environment]::GetEnvironmentVariable($name, "Machine")) {
		Write-Warning "$name is also set permanently (User or Machine). It is overridden for this launch only."
	}
}

If ($NoLaunch) { Return }

$saved = @{}
ForEach ($name in $vars.Keys) { $saved[$name] = [Environment]::GetEnvironmentVariable($name, "Process") }
Try {
	ForEach ($name in $vars.Keys) {
		# An empty value removes the var, so the client falls back to its own default.
		[Environment]::SetEnvironmentVariable($name, $(If ($vars[$name] -eq "") { $null } Else { $vars[$name] }), "Process")
	}
	Push-Location $PSScriptRoot
	Try {
		npm run start:multi $Instance
	}
	Finally {
		Pop-Location
	}
}
Finally {
	ForEach ($name in $vars.Keys) { [Environment]::SetEnvironmentVariable($name, $saved[$name], "Process") }
}
```