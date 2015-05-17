### DSL options

`Eye.application(name)` - add application, identified by name.

`group(name) { ... }` - add group of processes to application, useful to group restart, or to use chain restart.

`process(name) { ... }` - add process to application or to group