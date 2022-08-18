Tasks can have arguments passed to them.

To pass arguments, just add them when calling the task from the cli: `--argumentname=argumentvalue`

In your task, you can then check if a specific argument was set and get the value of a specific argument.
```go
value := gotaskr.GetArgument("name", "defaultValue")
argumentIsSet := gotaskr.HasArgument("name")
```