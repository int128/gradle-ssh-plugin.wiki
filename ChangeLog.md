v0.1.10
-------
Released on 2013-11-10
* Bug fix
 * #41 File transfer operation causes java.lang.AssertionError after execution

v0.1.9
------
Released on 2013-10-18
* Bug fix
 * #34 Fixed executeBackground() to check exit status of the command
 * #35 Fixed execute() returns wrong value if output contains no line separator
* Enhancement
 * Updated dependencies (Gradle 1.8, jsch-0.1.50, sshd-core-0.9.0)
 * #37 Added charset encoding support for command execution
* Improvement
 * #36 Reduced interval time of loop waiting for pending channels
 * #38 Use each class loggers instead of project logger
 * Fixed code inspection warnings and improved type safety
 * Added integration tests using SSH server
 * Rewrote tests with Spock

v0.1.8
------
Released on 2013-10-03
* Bug fixes
 * Fixed checking authentication failure in sudo execution
* Enhancement
 * #29 Added log level parameters to suppress command output (thanks to @zippy1978)

v0.1.7
------
Released on 2013-06-11
* Enhancement
 * #26 Added a parameter for providing a passphrase for private keys (thanks to @n3utrino and @rundis)

v0.1.6
------
Released on 2013-04-08
* Enhancement
 * #17 Changed execute() and executeSudo() method to return command output
* Improvement
 * Added tests with Spock
 * Added integration tests using SSH server stub
 * Added Gradle wrapper
 * Added Travis CI status

v0.1.5
------
Released on 2013-03-08
* Enhancement
 * #18 Added supporting password prompts for sudo commands (thanks to @rundis)

v0.1.4
------
Released on 2013-03-07
* Enhancement
 * #14 Added parameters for retrying connection
* Improvement
 * #19 Fixed password authentication bug for Maven publish

v0.1.3
------
Released on 2012-12-16
* Enhancement
 * #8 Improved role functionality
 * #9 Added a remote host property in the operation closure scope
* Improvement
 * #12 Use the Maven central repository
 * Added a task for Maven publish

v0.1.2
------
Released on 2012-11-29
* Enhancement
 * #2 Added parameters for JSch options

v0.1.1
------
Released on 2012-11-28
* Bug fixes
 * #4 Fixed NPE if no identity is given
* Enhancement
 * #3 Added checking result of remote execution
 * #7 Supporting remote host container inheritance for multi-project

v0.1.0
------
First release on 2012-11-24.