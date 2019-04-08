# SuperNode数据存储
## 目录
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

## 文件
- key.json 包含了该节点的助记词，可以使用该助记词恢复钱包；
- log.txt 为挖矿程序的日志文件；
- trustnote.sqlite 为数据库文件。

# 基础查询
1. 查询助记词
   进入数据目录，浏览key.json
```
cat key.json
```

# RPC