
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
