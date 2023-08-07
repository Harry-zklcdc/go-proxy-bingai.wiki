## 部署方式

核心代码 [worker.js](https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/worker.js)

具体部署 Cloudflare Workers 教程自行查询，大概如下


1. [注册 Cloudflare 账号](https://dash.cloudflare.com/sign-up)；
2. 创建 Worker 服务；
3. 复制 [worker.js](https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/worker.js) 全部代码，粘贴至创建的服务中；
4. 修改最上面的两个Cookie变量；
5. 保存并部署；
6. 触发器 中自定义访问域名。

## 已知问题

- 无法获取历史聊天记录