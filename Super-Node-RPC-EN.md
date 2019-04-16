
## RPC interface list

### Get Current Node Information
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getinfo", "params":[] }' http://127.0.0.1:6553
```
Example output from the command above:
```
{"last_mci":63136,"last_stable_mci":63136,"count_unhandled":0}
```
Which contains the following:
- last_mci: The largest MCI (Main Chain Index) of the current node
- last_stable_mci: The largest stable unit MCI of the current node
- count_unhandled: Number of units to be processed by the current node

### Query Wallet Address
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getMyAddress", "params":[] }' http://127.0.0.1:6553
```

### Query Wallet Balance
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getbalance", "params":["4T7YVRUWMVAJIBSWCP35C7OGCX33SAYO"] }' http://127.0.0.1:6553
```
In the command above, *params* specifies the address to be queried. This command can only query the balance of the current Supernode address.
Example output from the command above:
```
{"base":{"stable":27924300957,"pending":0}}
```
Which contains the following:
- stable: The available balance (in Radians)in the current address
- pending: Unconfirmed balance in current address
**Note that the unit of the returned amounts are in Radians (RAD) and 1,000,000 RADs are equivalent to 1 Ring (RNG)**

### Creating a Transaction
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"sendtoaddress", "params":["BVVJ2K7ENPZZ3VYZFWQWK7ISPCATFIW3", 1000000] }' http://127.0.0.1:6553
```
Where *params* specifies the receiving address and the transfer amount in RADs. 
**Note that the unit of the returned amounts are in Radians (RAD) and 1,000,000 RADs are equivalent to 1 Ring (RNG)**


### Query Transaction History
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"listtransactions", "params":[] }' http://127.0.0.1:6553
```
Returns historical transaction information related to the current node. Here is an example of some of the output:
```
[{"action":"sent","amount":17751564,"addressTo":"A3TEKUPJMRKNKJBO2NOKLGKONMFWLR7P","confirmations":1,"unit":"b18RhLdpfR6ZFDtmcnmP96Dbyjmw8zJeds9U1zdg4BA=","fee":0,"time":" 1554965692","level":72187,"mci":62847,"round_index":1503,"pow_type":3}]
```
Returns an array of all relevant transaction information, each of which includes:
- action: Transaction type, including sent, received, moved, invalid, etc.
- amount: Amount in RADs
- addressTo: Recipient address
- arrPayerAddresses: An array of payment addresses
- confirmations: Transaction confirmation status (stable)
- unit: Unit id
- fee: Transaction fee
- level: Unit level
- mci: Unit MCI (equivalent to blockheight)
- round_index: Consensus round number (normal unit is empty)
- pow_type: Unit type (normal unit is empty), (1.) mining unit, (2.) TrustME unit, (3.) Coinbase unit
Example of passing parameters:
1. Query all relevant transaction information based on the address
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"listtransactions", "params":["JNA6YWLKFQG7PFF6F32KTXBUAHRAFSET"] }' http://127.0.0.1:6553
```
2. Get all relevant transaction information of the current wallet
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"listtransactions", "params":{} }' http://127.0.0.1:6553
```
3. Get all relevant transaction information greater than one mci
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"listtransactions", "params":{ "since_mci":62800 } }' http://127.0.0.1:6553
```
4. Get a transaction information based on unit
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"listtransactions", "params":{ "unit":"b18RhLdpfR6ZFDtmcnmP96Dbyjmw8zJeds9U1zdg4BA="} }' http://127.0. 0.1:6553
```
### Is the address valid?
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"checkAddress", "params":["BVVJ2K7ENPZZ3VYZFWQWK7ISPCATFIW3"] }' http://127.0.0.1:6553
```
Where params specifies the address to be queried.

### Query the total number of units in the current node
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"getTotalNumOfUnits", "params":[] }' http://127.0.0.1:6553
```

### Query unit details
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"getUnitInfo", "params":["b18RhLdpfR6ZFDtmcnmP96Dbyjmw8zJeds9U1zdg4BA="] }' http://127.0.0.1:6553
```
Where params specifies the unit to be queried.

### Get peer list
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"getPeerList", "params":[] }' http://127.0.0.1:6553
```
Example of the above command execution result:
```
{"incoming connections":"[\"58.132.177.157:3463\"]","outgoing connections":"[\"ws://119.28.23.97:9193\",\"ws://119.28.128.192 :9193\",\"ws://119.28.191.240:9193\",\"ws://119.28.14.51:9193\",\"ws://119.28.143.96:9193\",\"ws ://119.28.44.246:9193\"]"}
```
among them:
- incoming connections: all nodes connected to this node
- outgoing connections: all nodes connected to this node



### Create a deposit contract
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"createMinerAddress", "params":[1000000] }' http://127.0.0.1:6553
```
Among them, 1000000 is the amount of the deposit contract, the value can not be 0, and can not be greater than the amount of money to the SuperNode address.
If the deposit contract is created successfully, it will return the following format:
```
{"jsonrpc":"2.0","result":"W3MMU32YURN6XISK5YADI4QQXKRH5INK","id":1}
```
Among them, "W3MMU32YURN6XISK5YADI4QQXKRH5INK" is the deposit contract address of the current node.

### Mining status query
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"miningStatus", "params":[] }' http://127.0.0.1:6553
```
Example of the above command execution result:
```
{\"pow_count\":591,\"coinbase\":15806504738,\"balance\":{\"base\":{\"stable\":15906207226,\"pending\":0,\"is_private \":null}},\"current_round\":780,\"max_mci\":39983}
```
among them:
- pow_count: number of successful mining operations
- coinbase: The total amount of Coinbase that has been obtained, in units of note
- current_round: current round value
- max_mci: current stable height
- difficulty: current difficulty value
- totalMine: total mining volume
- totalPublishCoin: total circulation
- depositRatio: current mortgage rate
- inflationRatio: annualized inflation rate

Note: The current round and current stable height of the local ledger may be less than the actual value of the entire net.

### Get the duration of a round
```
Curl --data '{"jsonrpc":"2.0", "id":1, "method":"getDurationByRoundIndex", "params":[1530] }' http://127.0.0.1:6553
```
Where the parameter is the round number
```
{"jsonrpc":"2.0","result":278,"id":1}
```
The number in the result is in seconds.


## Other

### Quickly check network connections with log files
```
Tail -f log.txt | grep connection
```
Example of execution results:
```
Mon Apr 08 2019 16:43:09 GMT+0800 (CST): 13 incoming connections,
12 outgoing connections,
0 outgoing connections being opened
```

**note:**
- ** This article applies to Explorer and SuperNode. But for security reasons, the SuperNode's RPC interface only allows local access**
- **Please confirm that the SuperNode program is the latest version, no need to delete the local database**
  - [How to update the SuperNode program? ](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#%E6%9B%B4%E6%96%B0supernode%E7%A8%8B%E5%BA%8F)
- ** By modifying the rpcInterface and rpcPort of the conf.js file, you can modify the access permissions of the rpc interface. By default, 127.0.0.1 access is allowed. The default port is 6553**