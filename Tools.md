The included tools are part of the `gttools` package.

There is an easy wrapper for all available tools by using `gotaskr.Tools.`.

The tools usually use a settings object and a corresponding method to call the tool. The settings object contains the available parameters used by the tool. All settings objects include the base `ToolSettingsBase` object which has some generic properties useful for all tools. Also it provides the possibility to add additional arguments not supported by `gttools` already. This makes it possible to use unsupported or new parameters.

Example:
```go
settings := gttools.MvnRunSettings{ ... }
settings.Customize("-Dmaven.test.skip=true")
```