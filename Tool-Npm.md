This tool is a wrapper for running Npm.

Examples:
```go
// Install
installSettings = &gttools.NpmInstallSettings{
	PackageSpec: "cy2@3.4.3",
	SaveDev:     true,
	SaveExact:   true,
}
installSettings.OutputToConsole = true
err := gotaskr.Tools.Npm.Install(installSettings)

// Shortcut for run to simply run a script
err := gotaskr.Tools.Npm.RunScript(true, "cy:build")
```