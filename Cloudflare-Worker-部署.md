## 部署方式

核心代码 [worker.js](https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/worker.js)

具体部署 Cloudflare Workers 教程自行查询，大概如下


1. [注册 Cloudflare 账号](https://dash.cloudflare.com/sign-up)；
2. 创建 Worker 服务；
3. 复制 [worker.js](https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/worker.js) 全部代码，粘贴至创建的服务中；
4. 新建文件 [bjs.js](https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/bjs.js), 并粘贴对应文件内容；
5. 修改 `KievRPSSecAuth` 为随机长字符串；
6. 修改 `BYPASS_SERVER` 为人机验证服务器地址；
6. 保存并部署；
7. 触发器 中自定义访问域名。