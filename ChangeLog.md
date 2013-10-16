v0.1.10
-------
(in future)
* Adding deferred/promise support for concurrent operations

v0.1.9
------
(scheduled on 2013-10-16)
* #34 Fixed executeBackground() to check exit status of the command
* #35 Fixed execute() returns wrong value if output contains no line separator
* #36 Reduced interval time of loop waiting for pending channels
* #37 Added charset encoding support for command execution
* #38 Use each class loggers instead of project logger
* Refactoring: Fixed code inspection warnings and improved type safety
* Refactoring: Added integration tests using SSH server

v0.1.8
------
Released on 2013-10-03
* #29 Added log level parameters to suppress command output (thanks to @zippy1978)
* Fixed scanning range of filtering password and checking authentication failure in sudo execution

v0.1.7
------
Released on 2013-06-11
* #26 Added a parameter for providing a passphrase for private keys (thanks to @n3utrino and @rundis)

v0.1.6
------
Released on 2013-04-08
* #17 Changed execute() and executeSudo() method to return command output

v0.1.5
------
Released on 2013-03-08
* #18 Added supporting password prompts for sudo commands (thanks to @rundis)

v0.1.4
------
Released on 2013-03-07
* #14 Added parameters for retrying connection

v0.1.3
------
Released on 2012-12-16
* #8 Improved role functionality
* #9 Added a remote host property in the operation closure scope
* #12 Use Maven central repository

v0.1.2
------
Released on 2012-11-29
* #2 Added parameters for JSch options

v0.1.1
------
Released on 2012-11-28
* #3 Added checking result of remote execution
* #4 Fixed NPE if no identity is given
* #7 Supporting remote host container inheritance for multi-project

v0.1.0
------
First release on 2012-11-24.