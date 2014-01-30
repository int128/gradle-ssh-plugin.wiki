Migration guide for known_hosts
===============================


Specification
-------------

* v0.2.2 or past
  * Default
    * does not work due to host key checking
  * Always need to specify `config('StrictHostKeyChecking', 'no')`
    * strict host key checking = no
    * known hosts = none
* v0.2.3
  * Default
    * strict host key checking = yes
    * known hosts = `~/.ssh/known_hosts`
  * Specify `knownHosts = file('my_known_hosts')` to use custom known_hosts
    * strict host key checking = yes
    * known hosts = my_known_hosts
  * Specify `knownHosts = null` to turn off host key checking
    * strict host key checking = no
    * known hosts = null
  * Specify `config('StrictHostKeyChecking', 'no')` for backward compatibility
    * strict host key checking = no
    * known hosts = null
* v0.3.0
  * Default
    * strict host key checking = yes
    * known hosts = `~/.ssh/known_hosts`
  * Specify `knownHosts = file('my_known_hosts')` to use custom known_hosts
    * strict host key checking = yes
    * known hosts = my_known_hosts
  * Specify `knownHosts = null` to turn off host key checking
    * strict host key checking = no
    * known hosts = null
