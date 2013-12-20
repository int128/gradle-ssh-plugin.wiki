```groovy
apply plugin: 'ssh'

ext.enablePassword = 'password'
ext.backupDir = '.'
ext.backupFilePostfix = new Date().format('yyyyMMdd')

ssh {
  config(StrictHostKeyChecking: 'no')
}

remotes {
  sw01 {
    host = '192.168.1.1'
    user = 'user'
    password = 'password'
  }
}

task backupVersion(type: SshTask) {
  session(remotes.sw01) {
    def version = execute('show version')
    file("$backupDir/show-version.${backupFilePostfix}.txt").withWriter { it.write(version) }
  }
}

task backupConfig(type: SshTask) {
  session(remotes.sw01) {
    file("$backupDir/show-config.${backupFilePostfix}.txt").withWriter { writer ->
      shell {
        interaction {
          when(partial: ~/.*>/) {
            standardInput << 'terminal length 0' << '\n'
            standardInput << 'enable' << '\n'

            when(partial: /Password: /) {
              standardInput << enablePassword << '\n'

              when(partial: ~/.*#/) {
                standardInput << 'show run\n'

                when(partial: ~/.*[#>]/) {
                  standardInput << 'exit\n'
                }
                when(line: _) { line -> writer << line << '\n' }
              }
            }
          }
        }
      }
    }
  }
}
```