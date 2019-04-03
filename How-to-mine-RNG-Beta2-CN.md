# Prerequisites

* Linux, MacOS 或者 Windows
* 主流CPU A relatively recent CPU
* 公网IP或可访问地址 A public network IP or reachable URL

# 环境配置
## Ubuntu 18.04
### 安装 Node.js
打开终端，分别执行以下命令：
```
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
```
```
sudo apt-get install -y nodejs
```
安装完成后，在终端中输入以下命令检查安装结果：
```
node -v
```
```
npm -v
```

### 安装 git
```
sudo apt-get install git
```
### 安装sqlite
```
sudo apt-get install sqlite3
```
# 


# SuperNode部署
## Ubuntu 18.04

### 下载SuperNode程序
https://github.com/trustnote/trustnote-pow-supernode

### 安装钱包
安装钱包的目的可以将押金安全地址和Coinbase地址指定到钱包地址，方便观察挖矿收益，也可确保SuperNode资金安全。
1. 访问 [https://github.com/trustnote/trustnote-pow-wallet/releases](https://github.com/trustnote/trustnote-pow-wallet/releases)，下载钱包。
   - 目前仅提供Windows钱包，zip是免安装版，解压后可直接运行
2. 按照钱包提示操作，保存助记词，记录*设备地址*和*钱包地址*。

### 更改SuperNode配置文件
1. 进入SuperNode目录
```
cd ./trustnote-pow-supernode
```
2. 编辑conf.js
```
vim conf.js
```

