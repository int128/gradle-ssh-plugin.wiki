## Entities

### Remote host
A remote host has following properties:
* name
* address and port
* gateway
* authentication method (password, identity and agent)
* roles

Remote hosts are created by the remote hosts container.

### Remote hosts container
A Gradle project has a remote hosts container. A remote hosts container is an aggregate of remote hosts.

### Task
In evaluation phase, a task accepts one or more sessions.
In execution phase, the task will establish a connection to the remote host and execute the closure.

### Session
A session consists of the remote host and a closure. Sessions are created by a task in evaluation phase, and executed by the task in execution phase.

## Value objects

### SSH settings

### Task settings
