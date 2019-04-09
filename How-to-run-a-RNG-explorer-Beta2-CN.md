# 环境配置
搭建Ring Network Explorer所需的环境与[[How to mine RNG (Beta2 CN)|How-to-mine-RNG-Beta2-CN]]相同，参见[Super Node环境配置](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)

# Explorer部署
Ring Network Explorer部署与[SuperNode部署](https://github.com/ringnetwork/docs/wiki/How-to-mine-RNG-Beta2-CN/#supernode%E9%83%A8%E7%BD%B2)相似，主要区别是Explorer的git仓库与Super Node不同，并且启动脚本不同。

[https://github.com/trustnote/trustnote-pow-explorer](https://github.com/trustnote/trustnote-pow-explorer)
- git clone 

以下部署和配置不区分操作系统。Windows系统可在“Git Bash”中执行命令。

## 下载SuperNode程序
[https://github.com/trustnote/trustnote-pow-explorer](https://github.com/trustnote/trustnote-pow-explorer)

```
git clone https://github.com/trustnote/trustnote-pow-explorer.git
```

## 更改Explorer配置文件
1. 进入Explorer目录
```
cd ./trustnote-pow-explorer
```
2. 编辑conf.js
   - 设置你的Explorer端口：
```
exports.webPort = 8000;//你的浏览器端口
```
   - 设置你的IP地址和端口：
```
exports.port = 9193;//你的本地开放端口
exports.myUrl = 'ws://IP or URL: xxxx';//你的公网IP或URL:你的公网端口
```
   - 其它内容无需修改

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

# 启动Explorer
利用pm2启动Explorer，使其在后台运行：
```
pm2 start explorer.js --name explorer
```
启动成功后，查看运行日志。（更多pm2的使用方法，参见[quick-start](https://pm2.io/doc/en/runtime/quick-start/)）
```
pm2 logs explorer
```

# 访问Explorer
请使用Chrome浏览器访问，若你的webPort是8000，则本地访问： https://127.0.0.1:8000 ，或者访问： https://你的公网IP:8000