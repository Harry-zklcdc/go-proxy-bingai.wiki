> [!NOTE]
>
> 在正式进行 Vercel 部署之前请先完成「[Cloudflare Worker 部署](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-%E9%83%A8%E7%BD%B2)」, 并确保域名绑定至 Cloudflare

## 1. 注册账号

> [!NOTE]
>
> 如果你已经注册账号了, 可以跳过此步骤, 进入下一步骤

进入 [Vercel 官网](https://vercel.com/), 点击右上角的「Sign Up」按钮开始注册

<img width="1288" alt="image-20240130133646673" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/69eb1835-c344-4bfc-a622-793c7dea0f74">
点击「Hobby」, 并填入你的用户名, 然后点击「Continue」

<img width="1285" alt="image-20240130133933476" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/1c0c2243-24a2-4dd5-8d40-ba0e47d0452a">

点击「Continue with Github」, 登录并绑定你的 Github 账号

<img width="1288" alt="image-20240130134004519" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/7975020c-1672-45dd-aa06-864e8a2c762e">

进入此页面, 代表注册完成 🎉！

> 点击 Install 来连接 Github 和 Vercel

<img width="1287" alt="image-20240130134401223" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/72fa70f2-cb32-46b0-b298-4991c162af27">


## 2. 部署项目

> [!TIP]
> 如果你已经完成了「[Cloudflare Worker 部署](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-%E9%83%A8%E7%BD%B2)」，可以直接进入在 Vercel 导入仓库的步骤

进入 Github [项目地址](https://github.com/Harry-zklcdc/go-proxy-bingai), 点击「Fork 按钮」

<img width="1288" alt="image-20240130135009512" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/97f94fff-dc9d-4ff3-9f59-2daea7ce5042">

然后点击「Create fork」按钮

<img width="1288" alt="image-20240130135046269" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/e6cb6e37-1424-4a5f-a9ad-ba1a73941bea">

等待 fork 完成后, 回到Vercel, 找到刚才fork 的项目, 点击「Import」按钮

<img width="1288" alt="image-20240130135340560" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/bd99665c-b892-4945-b07e-bf26aa1c0e31">

在「Environment Variables」中填入`BYPASS_SERVER`, 即「人机验证服务地址」, 比如

```bash
https://bypass.zklcdc.xyz
```

效果如下, 然后点击「Add」按钮

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/a97d9bf9-6363-48e9-9041-452b57c4e689)

然后再点击「Deploy」按钮, 等待部署完成, 在此期间可以先完成接下来的操作


### ⚠️ 注意

如果部署错误, 请更改 Node 版本为 `18.x`

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/d5f27b6f-36f2-44d6-bbd2-c573dcd7a003)



## 3. 绑定域名

> [!NOTE]
>
> Vercel 提供的域名在中国大陆地区易遭受 DNS 污染导致无法访问, 建议绑定域名

进入 Vercel 控制台, 点击项目右上方三个点, 进入「Settings」设置

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/f93eeb0c-d22a-486c-8ad2-23094c4c866d)

然后点击「Domains」, 填入自己的域名, 然后点击「Add」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/31651976-2833-45e0-be0a-8f4cd31919f3)
然后到 Cloudflare 控制台中添加对应的域名解析, 一共两次, 一次是 TXT 解析, 一次是 CNAME 解析

（具体添加解析方法请出门右拐隔壁百度 or Google）

> [!NOTE]
>
> 添加解析时, 请把 Cloudflare 代理打开, 如下图所示

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/b0c564f2-ddce-4271-8b91-5018b91f93c1)



## 4. 修改 Cloudflare Worker 路由

进入 Cloudflare Worker 控制台, 点击「触发器」, 然后点击「添加路由」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/de5ceb88-b996-43ec-9868-19e0f9e8546b)

然后在路由中添加`刚才绑定的域名 + /sydney/*` 和 `刚才绑定的域名 + /designer/rtc/*`, 比如：

~~~bash
bingai-demo.zklcdc.xyz/sydney/*
bingai-demo.zklcdc.xyz/designer/rtc/*
bingai-demo.zklcdc.xyz/opaluqu/*
~~~

然后区域选择你的域名, 最后点击「添加路由」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/0a487856-4745-48c2-be45-63c4f5f78d3c)

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/49dea2bf-84d2-4d6e-b0c2-14fc77165e15)

等待 Vercel 部署完成, 即可使用绑定的域名访问



## 5. 后续升级

在 Fork 的项目地址中, 点击「Sync Fork」, 等待 Vercel 自动部署完成后即可

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/16ca803a-fe4b-431e-97b0-f04b8a217220)