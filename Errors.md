All tasks need to return an `error` or `nil`. In case of `error`, gotaskr will abort and do not run additional tasks.

If a task gets into a `panic`, gotaskr will catch it and gracefully abort.