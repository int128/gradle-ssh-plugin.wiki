from v0.2.2 to v0.2.3
---------------------

Since v0.2.3, strict host key checking is available.

### `knownHosts` property has been introduced
By default, strict host key checking is enabled with known-hosts file `~/.ssh/known_hosts`.

Known-hosts file can be specified by `knownHosts` property, e.g.:
```groovy
ssh {
  knownHosts = file('my_known_hosts')
}
```

To turn off strict host key checking, set `knownHosts` property to:
```groovy
ssh {
  knownHosts = allowAnyHosts
}
```

### `config()` has been deprecated
`config()` will be no longer supported in v0.3.0.

Remove `config(StrictHostKeyChecking: 'no')` from global settings. Do not specify `StrictHostKeyChecking` config and `knownHosts` property together.


Specification
-------------

* v0.2.2 or past
  * Default
    * does not work due to host key checking
  * Always need to specify `config('StrictHostKeyChecking', 'no')`
    * jsch strict host key checking = no
    * jsch known hosts = none
* v0.2.3
  * Default
    * jsch strict host key checking = yes
    * jsch known hosts = `~/.ssh/known_hosts`
  * Specify `knownHosts = file('my_known_hosts')` to use custom known_hosts
    * jsch strict host key checking = yes
    * jsch known hosts = `my_known_hosts`
  * Specify `knownHosts = allowAnyHosts` to turn off host key checking
    * jsch strict host key checking = no
    * jsch known hosts = null
  * Specify `config('StrictHostKeyChecking', 'no')` for backward compatibility
    * jsch strict host key checking = no
    * jsch known hosts = null
* v0.3.0
  * Default
    * jsch strict host key checking = yes
    * jsch known hosts = `~/.ssh/known_hosts`
  * Specify `knownHosts = file('my_known_hosts')` to use custom known_hosts
    * jsch strict host key checking = yes
    * jsch known hosts = my_known_hosts
  * Specify `knownHosts = allowAnyHosts` to turn off host key checking
    * jsch strict host key checking = no
    * jsch known hosts = null
