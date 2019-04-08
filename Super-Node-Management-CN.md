# 数据存储位置
## SuperNode数据目录
Linux: 
```
~/.config/trustnote-pow-supernode/
```
MacOS:
```
~/Library/Application Support/trustnote-pow-supernode/
```
Windows: 
```
%LOCALAPPDATA%\trustnote-pow-supernode
```

Super Node数据文件:
- keys.json 密钥文件，包含该SuperNode的助记词；
- log.txt 挖矿程序的日志文件；
- *.sqlite 数据库文件。

## 钱包App数据目录
Linux: 
```
~/.config/trustnote-wallet-beta2/
```
MacOS:
```
~/Library/Application Support/trustnote-wallet-beta2/
```
Windows:
```
%LOCALAPPDATA%\trustnote-wallet-beta2
```

# 管理
## 查询助记词
进入数据目录，直接用本文编辑器打开key.json文件，或者在终端中查看该文件。
```
cat key.json
```

## RPC命令

**注意：使用RPC命令前，请重新部署SuperNode。若无特殊说明，无需删除本地数据库，SuperNode原来的”。**

### 查询当前地址
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getMyAddress", "params":[] }' http://127.0.0.1:6553
```

### 获取任意地址的余额
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getbalance", "params":["4T7YVRUWMVAJIBSWCP35C7OGCX33SAYO"] }' http://127.0.0.1:6553
```
其中，params指定要查询的地址。此命令可以查询任意地址的余额，若指定为SuperNode地址，则查询SuperNode余额。

### 交易
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"sendtoaddress", "params":["BVVJ2K7ENPZZ3VYZFWQWK7ISPCATFIW3", 1000000] }' http://127.0.0.1:6553
```
其中，params指定接收地址和转账金额。**注意，金额数量的单位是note**，1000000表示发送 1 MN，即 1 RNG。

### 获取peer list
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"getPeerList", "params":[] }' http://127.0.0.1:6553
```

### 状态查询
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
- balance：当前地址余额
  - stable：已稳定的数量
  - pending：未稳定的数量
  - is_private：是否是隐私币
- current_round：当前轮次值
- max_mci：当前稳定高度
注意：本地账本的当前轮次和当前稳定高度可能小于全网的实际值。

## 常用SQL查询
查询数据库前，先进入本地数据目录，用sqlite3打开数据库文件，如：
```
sqlite3 "sqlite文件名"
```
查询结束后，推出SQL查询，在sqlite3交互终端中输入：
```
.exit
```

### 查询当前连接的peer
```
select * from peers;
```

### 获取所有peer
```
select * from peer_hosts;
```

### 获取所有peer的url
```
select * from peer_host_urls; 
```

### 查询本地数据库中的单元总数
```
select count(*) from units;
```

### 查询单元内容
```
select * from units where unit='查询单元的哈希';
```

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