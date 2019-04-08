# 数据存储位置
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
- *.sqlite 为数据库文件。

# 管理
## 查询助记词
   进入数据目录，直接用本文编辑器打开key.json文件，或者在终端中查看该文件。
```
cat key.json
```

## RPC命令

## SQL查询
