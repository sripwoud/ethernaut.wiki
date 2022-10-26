**WIP: progressively moving content of the [README](https://github.com/r1oga/ethernaut#readme) into this wiki.**

The Ethernaut is a Web3/Solidity based wargame inspired from [overthewire.org](https://overthewire.org/wargames/), played in the Ethereum Virtual Machine. Each level is a smart contract that needs to be 'hacked'.

# Getting Started
0. Install [foundry](https://book.getfoundry.sh/getting-started/installation)
1. Clone repository
   ```commandline
    git clone -b forge --single-branch git@github.com:r1oga/ethernaut.git
   ```
2. Run tests
   - all
     ```commandline
     forge test
     ```
   - for a specific `LevelName`:
     ```commandline
     forge test --mc LevelName
     ```