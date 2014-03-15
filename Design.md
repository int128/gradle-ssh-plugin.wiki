## Entities

### Remote host
A remote host has following properties:
* name
* address and port
* gateway
* authentication method (password, identity and agent)
* roles

Remote hosts are created by the remote hosts container.

### Remote hosts container (`remotes`)
A Gradle project has a remote hosts container.

### Task (`SshTask`)
**In evaluation phase**, a task accepts one or more sessions.

**In execution phase**, the task will establish a connection to the remote host and 

### Session
A session consists of the remote host and a operation closure.


## Value objects

### SSH settings

### Task settings
