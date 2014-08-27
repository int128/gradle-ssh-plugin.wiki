Upcoming version 0.4.0 will contain drastic changes.


Environment changes
-------------------

New version will be based on Gradle 2.0 and Groovy 2.3.2.
It improves performance and stability.

Note that v0.3.10 can be run on Gradle 2.0 and keep the compatibility.


Specification changes
---------------------

New version will share same code base between the plugin and the standalone library (groovy-ssh).
So it introduces the new API which is available on both.

### project.ssh becomes the service

```groovy
task testTask1 << {
  ssh.run {
  }
}
```

### The ssh task has been deprecated

Before v0.4.0

```groovy
task testTask1(type: SshTask) {
  ssh {
    dryRun = true
  }
  session(remotes.webServer) {
    execute 'ls'
  }
}
```

Since v0.4.0

```groovy
task testTask1 << {
  ssh.run {
    settings {
      dryRun = true
    }
    session(remotes.webServer) {
      execute 'ls'
    }
  }
}
```


### sshexec has been deprecated

Before v0.4.0

```groovy
task testTask1 << {
  sshexec {
    ssh {
      dryRun = true
    }
    session(remotes.webServer) {
      execute 'ls'
    }
  }
}
```

Since v0.4.0

```groovy
task testTask1 << {
  ssh.run {
    settings {
      dryRun = true
    }
    session(remotes.webServer) {
      execute 'ls'
    }
  }
}
```
