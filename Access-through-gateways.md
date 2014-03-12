A remote host can be accessed through one or more gateways.

Through a gateway
-----------------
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

