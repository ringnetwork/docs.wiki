
## RPC接口列表

### 获取当前节点信息
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getinfo", "params":[] }' http://127.0.0.1:6553
```

### 查询当前地址
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getMyAddress", "params":[] }' http://127.0.0.1:6553
```

### 获取余额
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getbalance", "params":["4T7YVRUWMVAJIBSWCP35C7OGCX33SAYO"] }' http://127.0.0.1:6553
```
其中，params指定要查询的地址。此命令可以只能查询当前supernode地址的余额。

### 交易
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"sendtoaddress", "params":["BVVJ2K7ENPZZ3VYZFWQWK7ISPCATFIW3", 1000000] }' http://127.0.0.1:6553
```
其中，params指定接收地址和转账金额。**注意，金额数量的单位是note**，1000000表示发送 1 RNG。



### 获取peer list
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getPeerList", "params":[] }' http://127.0.0.1:6553
```

### 挖矿状态查询
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"miningStatus", "params":[] }' http://127.0.0.1:6553
```
上面命令执行结果示例：
```
{\"pow_count\":591,\"coinbase\":15806504738,\"balance\":{\"base\":{\"stable\":15906207226,\"pending\":0,\"is_private\":null}},\"current_round\":780,\"max_mci\":39983}
```
其中：
- pow_count：挖矿成功的次数
- coinbase：已获得的Coinbase总量，单位是note
- current_round：当前轮次值
- max_mci：当前稳定高度
- difficulty：当前难度值
- totalMine：总挖矿量
- totalPublishCoin：总发行量
- depositRatio：当前抵押率
- inflationRatio：年化通胀率
注意：本地账本的当前轮次和当前稳定高度可能小于全网的实际值。

### 查询地址是否有效
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"checkAddress", "params":["BVVJ2K7ENPZZ3VYZFWQWK7ISPCATFIW3"] }' http://127.0.0.1:6553
```
其中，params指定要查询的地址。

## 其它

### 利用日志文件快速查看网路连接情况
```
tail -f log.txt | grep connection
```
执行结果示例：
```
Mon Apr 08 2019 16:43:09 GMT+0800 (CST): 13 incoming connections,
			12 outgoing connections,
			0 outgoing connections being opened
```

**注意：**
- **本文适用于Explorer和SuperNode。但出于安全考虑，SuperNode的RPC接口仅允许本地访问**
- **请确认SuperNode程序是最新版，无需删除本地数据库**
  - [如何更新SuperNode程序？](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#%E6%9B%B4%E6%96%B0supernode%E7%A8%8B%E5%BA%8F)
- **通过修改conf.js文件的rpcInterface和rpcPort，可以修改rpc接口的访问权限，默认允许127.0.0.1访问，默认端口6553**
