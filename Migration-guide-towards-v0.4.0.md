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

Older API is still available in v0.4.0 but will be removed in future release.

### project.ssh becomes the service

`project.ssh` was global settings before v0.4.0, but will be the service since v0.4.0.

```groovy
ssh.settings {
  // apply global settings here
}

task testTask1 << {
  ssh.run {
    // execute sessions here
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
