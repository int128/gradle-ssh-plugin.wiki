A remote host can be accessed through one or more gateways.

Limitations
-----------
* Strict host key checking should be turned off because address of the real server and local port is different.

Through one gateway
-------------------
```groovy
remotes {
  gw01 {
    host = '10.2.3.4'
    user = 'gwuser'
  }
  web01 {
    host = '192.168.1.101'
    user = 'jenkins'
    gateway = remotes.gw01
  }
}
```
The plugin will:
* establish a connection to `10.2.3.4` (gw01) and request a port-fowarding tunnel from local port (automatically allocated; as X) to `192.168.1.101:22`.
* establish a connection to `127.0.0.1:X` (web01) and perform operations such as command execution or file transfer.

Through two-hop gateways
------------------------
```groovy
remotes {
  frontgw01 {
    host = '10.2.3.4'
    user = 'frontgwuser'
  }
  gw01 {
    host = '172.16.1.2'
    user = 'gwuser'
    gateway = remotes.frontgw01
  }
  web01 {
    host = '192.168.1.101'
    user = 'jenkins'
    gateway = remotes.gw01
  }
}
```
The plugin will:
* establish a connection to `10.2.3.4` (frontgw01) and request a port-fowarding tunnel from local port (automatically allocated; as X) to `172.16.1.2:22`.
* establish a connection to `127.0.0.1:X` (gw01) and request a port-fowarding tunnel from local port (automatically allocated; as Y) to `192.168.1.101:22`.
* establish a connection to `127.0.0.1:Y` (web01) and perform operations such as command execution or file transfer.
