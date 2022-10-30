# Getting Started
0. Install [foundry](https://book.getfoundry.sh/getting-started/installation)
1. Clone repository
   ```commandline
    git clone -b forge --single-branch git@github.com:r1oga/ethernaut.git
   ```
2. Run tests
   - all
     ```commandline
     forge test --silent
     ```
   - for a specific `LevelName`:
     ```commandline
     forge test --mc LevelName --silent
     ```