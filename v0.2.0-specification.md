Features
========
* `SshTask` will be removed. use `ssh` instead.

Defines remote hosts
--------------------
(same as v0.1.x)

* defines remote hosts in `remotes` block
* remotes._hostname_ is evaluated as a `Remote` instance
* remotes._rolename_ is evaluated as a list of `Remote` instances

```groovy
remotes {
  web01 {
    role('webServers')
    host = '192.168.1.101'
    //user = ...
  }
  web02 {
    role('webServers')
    host = '192.168.1.102'
    //user = ...
  }
}
```

Executes commands on one host
-----------------------------
* executes commands sequentially.
* raises a exception if the host returns error (non-zero status).
* blocks until commands are completed.
* TODO: allocates a pty.
* TODO: sends a password to sudo prompt.
* TODO: executes in parallel.

```groovy
task example << {
  ssh(remotes.web01) {
    execute('sleep 3')
    execute("echo ${remote.user}@${remote.host}:${remote.port}")  // after 3 seconds
  }
}
```

Executes commands on several hosts
----------------------------------
* executes commands on hosts in parallel.
* executes commands (in the ssh block) sequentially on each host.
* raises a exception if at least one host returns error.
* blocks until commands on all hosts are completed.

```groovy
task example << {
  ssh(remotes.webServers) {  // on web01 and web02 in parallel
    execute('sleep 3')
    execute("echo ${remote.user}@${remote.host}:${remote.port}")  // after 3 seconds
  }
}
```

Obtains result
--------------
* pass a closure to `execute` method.
* TODO: how to handle output stream

```groovy
task example << {
  ssh(remotes.web01) {
    execute('pidof httpd') { status, output ->
      // pidof command returns 1 if no process was found
      if (status == 1) {
        throw new GradleException('Apache httpd is not running')
      }
    }
  }
}
```

Uploads
-------
* uploads files if `File` or collection of `File`s is given.
* uploads content as a file if `String` is given.

```groovy
task example << {
  ssh(remotes.web01) {
    put(file('example.war'), '/opt/tomcat/default/webapps')
  }
}
```

Downloads
---------
(same as v0.1.0)

```groovy
task example << {
  ssh(remotes.web01) {
    get('/var/log/tomcat', file('build/tomcat-log'))
  }
}
```

Global options
--------------
* dry run
* TODO: known hosts
