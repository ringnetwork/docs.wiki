# Prerequisites

* Linux, MacOS or Windows
* A relatively recent CPU
* A public network IP or reachable URL

## 推荐配置
* 普通配置：4核8G，200G硬盘，云主机
* 最低配置：2核2G，100G硬盘，云主机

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

# SuperNode部署
## Ubuntu 18.04

### 下载SuperNode程序
https://github.com/trustnote/trustnote-pow-supernode

### 安装钱包
安装钱包的目的可以将押金安全地址和Coinbase地址指定到钱包地址，方便观察挖矿收益，也可确保SuperNode资金安全。
1. 访问 [https://github.com/trustnote/trustnote-pow-wallet/releases](https://github.com/trustnote/trustnote-pow-wallet/releases)，下载钱包。
   - 目前仅提供Windows钱包。**注意：钱包首次启动时，请选择全账本模式，否则交易无法确认**
2. 按照钱包提示操作，保存助记词，记录*设备地址*和*钱包地址*。
   - 设备地址获取方法：进入钱包主页面 -> 点击右下角的“钱包” -> 点击钱包页面右上角，进入“设置”页面 -> 在“设置”页面中可获得设备地址

### 更改SuperNode配置文件
1. 进入SuperNode目录
```
cd ./trustnote-pow-supernode
```
2. 编辑conf.js
   - 设置你的IP地址和端口，让其它节点发现你
     - exports.port = 9193;
     - exports.myUrl = 'ws://你的IP地址或者URL:9193';
   - 将*设备地址*赋值到*exports.safe_device_address*
     - exports.safe_device_address = "你的设备地址";
   - 将*钱包地址*赋值到*exports.safe_address*
     - exports.safe_address = "你的钱包地址";
   - 将*钱包地址*赋值到*exports.coinbase_address*
     - exports.coinbase_address = "你的钱包地址";
   - **注意：要在设备地址前后加双引号**

3. 确认修改结果
```
cat ./conf.js
```

修改后的conf.js示例：
```
/*jslint node: true */
"use strict";

/**
 *      for version control
 */
exports.clientName              = 'supernode-horsen';
exports.minClientVersion        = '1.1.0';


exports.WS_PROTOCOL = 'ws://';
// https://console.developers.google.com
exports.pushApiProjectNumber = 0;
exports.pushApiKey = '';

exports.port = 9193;
exports.myUrl = 'ws://119.28.213.23:9193';
exports.bServeAsHub = true;
exports.bSaveJointJson = true;
exports.bLight = false;
exports.bServeAsRpc = true;
exports.rpcInterface = '127.0.0.1';
exports.rpcPort = 6553;
exports.debug = false;


// byzantine
exports.IF_BYZANTINE = true;

// this is used by wallet vendor only, to redirect bug reports to developers' email
exports.bug_sink_email = 'admin@example.org';
exports.bugs_from_email = 'bugs@example.org';

exports.HEARTBEAT_TIMEOUT = 300*1000;

exports.initial_peers = [
    "ws://119.28.44.246:9193",
];

exports.storage = 'sqlite';

exports.deviceName = 'Supernode';
exports.permanent_pairing_secret = 'randomstring';

// change the address to your own
exports.safe_address = VWQ3WFTSUSVODREJASHZSHGWIZRUP6GV;
exports.safe_device_address = 0RSXLDX5GVTK73KXXAK4LSJWWVB72EI52;
exports.coinbase_address = VWQ3WFTSUSVODREJASHZSHGWIZRUP6GV;


exports.bSingleAddress = true;
exports.THRESHOLD_DISTANCE = 6;
exports.MIN_AVAILABLE_WITNESSINGS = 100;
exports.bPostTimestamp = false;

exports.start_mining_round = 0;
exports.maxWorkderCount = 0;

exports.KEYS_FILENAME = 'keys.json';

console.log('finished witness conf');
```

### 安装依赖包
```
npm install
```
此步骤会执行大约5到20分钟，视网络情况

# SuperNode启动
```
# ./trustnote_pow_supernode

node start.js
```

# 创建押金合约
 