1. `git clone https://github.com/Agoric/ag0.git && cd ag0`
2. `git checkout tags/agoric-3.1`
3. `make install`
4. `ag0 init follow --chain-id agoric-3`
5. `curl https://main.rpc.agoric.net/genesis | jq .result.genesis > $HOME/.agoric/config/genesis.json`
6. `ag0 start`
7. chain will halt at 3,565,000
8. `git checkout tags/agoric-upgrade-5`
9. `make install`
10. `ag0 start`
11. chain will halt at 5,901,622
12. `git checkout tags/agoric-upgrade-6`
13. `make install`
14. `ag0 start`