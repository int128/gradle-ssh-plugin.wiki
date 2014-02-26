Getting Started
---------------

### Prerequisite
* Java 6 or later
* Internet connection
* Remote host running SSH server

### Just 3 steps
Clone the [project template](https://github.com/int128/gradle-ssh).
```
git clone git@github.com:int128/gradle-ssh.git
```
Edit build.gradle to fit your remote host.
```groovy
remotes {
    localhost {
        host = 'localhost'
        user = System.properties['user.name']
        identity = file("${System.properties['user.home']}/.ssh/id_rsa")
    }
}
```
Run Gradle.
```
./gradlew exampleTask
```
Gradle will show platform version of your remote host.


Furthermore
-----------
* [FAQ](wiki/FAQ)
* [Migration guide for host key checking](wiki/Migration-guide-for-host-key-checking)


Build report
------------
Branch master:
* [Unit tests and integration tests](http://int128.github.io/gradle-ssh-plugin-doc/build/master/reports/tests)
* [Acceptance tests](https://github.com/int128/gradle-ssh-plugin-doc/blob/gh-pages/build/master/reports/acceptance-test.log)
* [GroovyDoc](http://int128.github.io/gradle-ssh-plugin-doc/build/master/docs/groovydoc)
