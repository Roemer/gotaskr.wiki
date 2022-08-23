Tasks can have arguments passed to them.

To pass arguments, just add them when calling the task from the cli: `--argumentname=argumentvalue`

You can also just use flags like `-x`. There, the value is just `true` if they were passed and they are nonexistent otherwise.

In your task, you can then check if a specific argument was set and get the value of a specific argument.
```go
value := gotaskr.GetArgument("name", "defaultValue")
argumentIsSet := gotaskr.HasArgument("name")
```