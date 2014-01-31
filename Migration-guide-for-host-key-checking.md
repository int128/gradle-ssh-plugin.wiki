from v0.2.2 to v0.2.3
---------------------

Default behavior of host key checking has been changed since v0.2.3.

### Strict host key checking
Strict host key checking is **enabled** by default.

It can be turned off by following setting:
```groovy
ssh {
  knownHosts = null
}
```

### Known-hosts file
`~/.ssh/known_hosts` (`~` means home directory of execute user) is used by default. Known-hosts file can be specified by following setting:
```groovy
ssh {
  knownHosts = file('my_known_hosts')
}
```

### Deprecated
`config()` in global settings will be no longer supported in v0.3.0.

Please remove `config('StrictHostKeyChecking', 'no')` in global settings.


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
  * Specify `knownHosts = null` to turn off host key checking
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
  * Specify `knownHosts = null` to turn off host key checking
    * jsch strict host key checking = no
    * jsch known hosts = null
