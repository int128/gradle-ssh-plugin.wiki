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
A remote hosts container is an aggregate of remote hosts. Containers are managed by Gradle.

### Task
A task is an aggregate of sessions.
The task will do in execution phase:

1. Establish a connection for each session.
2. Execute the closure for each established session.

### Session
A session consists of the remote host and a closure. Sessions are created by a task in evaluation phase.

### Established session

## Value objects

### SSH settings

### Task settings
