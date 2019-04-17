**目录**
- [硬件配置](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#%E7%A1%AC%E4%BB%B6%E9%85%8D%E7%BD%AE)
- [环境配置](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
  - [Linux](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#linuxubuntu-1804)
  - [MacOS](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#macos)
  - [Windows](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#windows)
- [部署](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#supernode%E9%83%A8%E7%BD%B2)
- [运行](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#%E5%90%AF%E5%8A%A8supernode)
- [申请测试币](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#%E7%94%B3%E8%AF%B7%E6%B5%8B%E8%AF%95%E5%B8%81)
- [创建押金合约](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#%E5%88%9B%E5%BB%BA%E6%8A%BC%E9%87%91%E5%90%88%E7%BA%A6)
- [管理和维护](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN#supernode%E7%AE%A1%E7%90%86%E7%BB%B4%E6%8A%A4)

---

# 硬件配置
* 推荐配置：4核8G，200G硬盘，公网IP或URL
* 最低配置：2核2G，100G硬盘，公网IP或URL

---

# 环境配置
## Linux(Ubuntu 18.04)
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

**推荐安装cnpm**，替代npm，加快后续部署，cnpm安装命令：
```
sudo npm install -g cnpm --registry=https://registry.npm.taobao.org
```

### 安装 git
```
sudo apt-get install git
```
### 安装sqlite
```
sudo apt-get install sqlite3
```
### 安装pm2
```
sudo npm install pm2 -g
```
安装完成后，输入以下命令检查是否安装成功：
```
pm2 --version
```

## MacOS
### 安装Node.js
下载官方Mac安装包：[node-v8.15.1.pkg](https://nodejs.org/download/release/v8.15.1/node-v8.15.1.pkg)

安装完成后，在终端中输入以下命令检查安装结果：
```
node -v
```
```
npm -v
```

**推荐安装cnpm**，替代npm，加快后续部署，cnpm安装命令：
```
npm install -g cnpm --registry=https://registry.npm.taobao.org
```

### 安装git
系统自带，无需安装。若git命令无法执行，请根据系统提示操作。

### 安装sqlite
系统自带，无需安装。

### 安装pm2
在终端中执行以下命令：
```
sudo npm install pm2 -g
```

## Windows
### 安装Node.js
下载官方Windows安装包：[node-v8.15.1-x64.msi](https://nodejs.org/download/release/v8.15.1/node-v8.15.1-x64.msi)

**推荐安装cnpm**，替代npm，加快后续部署，cnpm安装命令：
```
npm install -g cnpm --registry=https://registry.npm.taobao.org
```

### 安装git
下载官方Windows安装包：[Git](https://git-scm.com/download/win)

### 安装编译工具
以管理员身份打开PowerShell，执行以下命令：
```
cnpm install --global --production windows-build-tools
```
此命令会安装Python2.7和Visual Studio Build Tools 2017。
安装成功后，配置npm：
```
cnpm config set msvs_version 2017
```
添加Windows环境变量：
- GYP_MSVS_VERSION = 2017
- 将Python2.7的安装目录“%HOMEPATH%\.windows-build-tools\python27”添加到PATH变量

### 安装sqlite
访问sqlite网站：[www.sqlite.org/download.html](https://www.sqlite.org/download.html)

下载两个压缩包：[sqlite-dll](https://www.sqlite.org/2019/sqlite-dll-win32-x86-3270200.zip) [sqlite-tool](https://www.sqlite.org/2019/sqlite-tools-win32-x86-3270200.zip)

以管理员身份将这两个压缩包解压到“C:\WINDOWS\system32”文件夹。

### 安装pm2
以管理员身份运行“Git Bash”，执行以下命令：
```
cnpm install pm2 -g
```

---

# SuperNode部署
以下部署和配置不区分操作系统。Windows系统可在“Git Bash”中执行命令。
## 下载SuperNode程序
[https://github.com/ringnetwork/rng-supernode](https://github.com/ringnetwork/rng-supernode)

```
git clone https://github.com/ringnetwork/rng-supernode.git
```

## 安装钱包
安装钱包的目的可以将押金安全地址和Coinbase地址指定到钱包地址，方便观察挖矿收益，同时确保SuperNode资金安全。
1. 访问 [https://github.com/ringnetwork/rng-wallet/releases](https://github.com/ringnetwork/rng-wallet/releases)，下载钱包
   - 目前仅提供Windows钱包。**注意：钱包首次启动时，请选择全账本模式(第一项，"下载完整的账本")，否则无法交易**
2. 按照钱包提示操作，保存助记词，记录*设备地址*和*钱包地址*
   - 设备地址获取方法：进入钱包主页面 -> 点击右下角的“钱包” -> 点击钱包页面右上角，进入“设置”页面 -> 在“设置”页面中可获得设备地址

## 更改SuperNode配置文件
1. 进入SuperNode目录
```
cd ./rng-supernode
```
2. 编辑conf.js
   - 设置你的IP地址和端口，让其它节点发现你：
```
exports.port = 9193;//你的本地开放端口
exports.myUrl = 'ws://IP or URL: xxxx';//你的公网IP或URL:你的公网端口
```
   - 设置初始peer（可以在[http://explorer-beta2.ringnetwork.org:8000/](http://explorer-beta2.ringnetwork.org:8000/)找到在线的peer列表）：
```
exports.initial_peers = [
    "ws://119.28.44.246:9193",
];
```
   **注意：initial_peers不能与myUrl相同。**

   - 将钱包的*设备地址*赋值到*exports.safe_device_address*：
```
exports.safe_device_address = "你的设备地址";
```
   - 将*钱包地址*赋值到*exports.safe_address*：
```
exports.safe_address = "你的App钱包地址";
```
   - 将*钱包地址*赋值到*exports.coinbase_address*：
```
exports.coinbase_address = "你的钱包地址";//可以与safe_address不同
```
   - **注意：设备地址前后都要加双引号**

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
exports.safe_address = "VWQ3WFTSUSVODREJASHZSHGWIZRUP6GV"; //你的钱包地址
exports.safe_device_address = "0RSXLDX5GVTK73KXXAK4LSJWWVB72EI52"; //你的设备地址，在钱包里查看
exports.coinbase_address = "VWQ3WFTSUSVODREJASHZSHGWIZRUP6GV"; //你的钱包地址，可以与safe_address不同


exports.bSingleAddress = true;
exports.THRESHOLD_DISTANCE = 6;
exports.MIN_AVAILABLE_WITNESSINGS = 100;
exports.bPostTimestamp = false;

exports.start_mining_round = 0;
exports.maxWorkderCount = 0;

exports.KEYS_FILENAME = 'keys.json';

console.log('finished witness conf');
```

## 安装依赖包
**推荐用国内镜像安装依赖包**：
```
cnpm install
```
或者
```
npm install
```
用npm大约耗时5到20分钟，视网络情况。

---

# 启动SuperNode
利用pm2启动SuperNode，使其在后台运行：
```
# ./trustnote_pow_supernode

pm2 start start.js --name supernode
```
启动成功后，查看运行日志。（更多pm2的使用方法，参见[quick-start](https://pm2.io/doc/en/runtime/quick-start/)）
```
pm2 logs supernode
```

在日志中可以看到SuperNote地址，如：
```
...
Wed Apr 03 2019 16:00:35 GMT+0800 (CST): To release the terminal, type Ctrl-Z, then 'bg'
Wed Apr 03 2019 16:00:35 GMT+0800 (CST): my address: FAXUS4CYZNXE4EQDFOGOXT33IGHBX3SY
...
```
日志中，FAXUS4CYZNXE4EQDFOGOXT33IGHBX3SY是SuperNode地址。SuperNode地址可以接收token，用于创建押金合约。

在浏览器中输入你的“公网IP/URL:端口”，如果能显示信息，如“Upgrade Required”，说明网络通信正常。

---

# 申请测试币
1. 添加微信：“RNG隐私币天使”，申请加入挖矿讨论群。
2. 加入挖矿群后，发送你的SuperNode地址和myUrl，领取测试币。
3. 按照后续步骤，创建押金合约，使能挖矿。

---

# 创建押金合约
1. 向SuperNode地址打币，等待SuperNode接收token（约10秒钟）。
2. 保持SuperNode处于运行状态，在SuperNode本地开启一个新终端或新建一个到SuperNode的SSH连接，然后在新终端中执行以下命令：
```
curl --data '{"jsonrpc":"2.0", "id":1, "method":"createMinerAddress", "params":[1000000] }' http://127.0.0.1:6553
```
其中，1000000为打入押金合约的金额，该值不能为0，也不能大于给SuperNode地址打币的金额。

若押金合约创建成功，会返回如下格式的内容：
```
{"jsonrpc":"2.0","result":"W3MMU32YURN6XISK5YADI4QQXKRH5INK","id":1}
```
其中，"W3MMU32YURN6XISK5YADI4QQXKRH5INK"是该SuperNode的押金合约地址。

押金合约成功创建后，SuperNode会在账本同步结束后启动挖矿程序。提示信息及含义如下：
- Start Mining -- 已开始挖矿
- Mining Success -- 挖矿成功
- Coinbase Reward -- 获得挖矿奖励
如果能在钱包中看到挖矿奖励，说明SuperNode节点部署正常。

**可以向SuperNode押金合约支付更多Token，降低PoW难度**。

---

# SuperNode管理维护
## 数据存储目录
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

## 更新SuperNode程序
进入SuperNode程序目录，执行：
```
git pull
```
然后，更新依赖包：
```
cnpm install
```
或者
```
npm install
```
此方式，不会覆盖conf.js文件，无需重新配置SuperNode的网络、安全地址和Coinbase地址。

## 查询助记词
进入数据目录，直接用本文编辑器打开key.json文件，或者在终端中查看该文件。
```
cat key.json
```

## 利用日志文件快速查看网路连接情况
```
tail -f log.txt | grep connection
```
执行结果示例：
```
Mon Apr 08 2019 16:43:09 GMT+0800 (CST): 13 incoming connections,
			12 outgoing connections,
			0 outgoing connections being opened
```

## RPC接口
更多SuperNode管理和维护的相关内容，请参见[[Super Node RPC (CN) | Super-Node-RPC-CN]]。