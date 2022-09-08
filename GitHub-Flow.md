```mermaid
    %%{init: { 'logLevel': 'debug', 'theme': 'default' , 'themeVariables': {
              'git1': '#ff0000',
              'git2': '#0000ff',
              'git3': '#ff00ff',
              'git4': '#00ffff',
              'git5': '#ffff00',
              'git6': '#ff00ff',
              'git7': '#00ffff'
       } } }%%
  gitGraph
     commit id:"Start Project"
     branch hotfix/_name order: 1
     branch fix/node-package-prod order: 2
     branch unit-test/test-prod order: 3
     branch github/config-standard order: 4
     branch docker/config-standard order: 5
     branch pm2/config-standard order: 6
     branch dev order: 7
     branch fix/node-package-dev order: 8
     branch unit-test/test-dev order: 9
     branch github/config-dev order: 10
     branch docker/config-dev order: 11
     branch pm2/config-dev order: 12
     branch test order: 13
     branch fix/node-package-test order: 14
     branch unit-test/test-test order: 15
     branch github/config-test order: 16
     branch docker/config-test order: 17
     branch pm2/config-test order: 18
     branch uat order: 19
     branch fix/node-package-uat order: 20
     branch unit-test/test-uat order: 21
     branch github/config-uat order: 22
     branch docker/config-uat order: 23
     branch pm2/config-uat order: 24
     branch beta order: 25
     branch fix/node-package-beta order: 26
     branch unit-test/test-beta order: 27
     branch github/config-beta order: 28
     branch docker/config-beta order: 29
     branch pm2/config-beta order: 30
     branch release order: 31
```