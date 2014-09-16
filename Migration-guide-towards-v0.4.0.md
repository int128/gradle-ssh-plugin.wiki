New version will be based on Gradle 2.x and Groovy 2.3.x.
It improves performance and stability.


Specification changes
---------------------

New version depends on `groovy-ssh` library and introduces the new API.
Deprecated API is still available but will be removed in future.

### Use `ssh.settings` for global settings

Deprecated API

```groovy
ssh {
  // apply global settings here
}
```

New API

```groovy
ssh.settings {
  // apply global settings here
}
```

### Use `ssh.run` instead of SshTask or sshexec

Deprecated API (SshTask)

```groovy
task testTask1(type: SshTask) {
  ssh {
    // apply task specific settings here
    dryRun = true
  }
  session(remotes.webServer) {
    // describe operations here
    execute 'ls'
  }
}
```

Deprecated API (sshexec)

```groovy
task testTask1 << {
  sshexec {
    ssh {
      // apply one-time settings here
      dryRun = true
    }
    session(remotes.webServer) {
      // describe operations here
      execute 'ls'
    }
  }
}
```

New API

```groovy
task testTask1 << {
  ssh.run {
    settings {
      // apply one-time settings here
      dryRun = true
    }
    session(ssh.remotes.webServer) {
      // describe operations here
      execute 'ls'
    }
  }
}
```
