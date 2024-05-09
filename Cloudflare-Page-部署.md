## 1. 注册 Cloudflare 账号

具体注册方法请出门右拐隔壁百度 or Google



## 2. Fork 仓库

进入 Github [项目地址](https://github.com/Harry-zklcdc/go-proxy-bingai), 点击「Fork 按钮」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/97f94fff-dc9d-4ff3-9f59-2daea7ce5042)

然后点击「Create fork」按钮

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/e6cb6e37-1424-4a5f-a9ad-ba1a73941bea)

等待 fork 完成, 然后进入下一步



## 3. 部署

登录账户后, 依次点击「Workers 和 Pages」->「创建应用程序」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/705ef152-d722-41bb-a889-e7067fb70ece)

然后点击「Pages」-> 「连接到 Git」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/48b97d46-2b4d-4279-a07b-f3aae96b8dcc)

然后点击「连接到 Github」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/ca302cb7-c1cf-4258-b62a-26b8317c10d8)

在跳转的页面中，选择「All repositories」->「Install & Authorize」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/4dd6960e-c1db-49dd-8d7d-ed9e0697afa1)

返回 Cloudflare Pages 的创建页面后, 选择对应的账号, 然后选择「go-proxy-bingai」仓库, 最后点击「开始设置」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/c0ec8e75-4c9d-4395-8219-eb98b884f906)

设置「构建命令」为

```bash
./cloudflare/build.sh
```

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/332b58d5-edf8-4450-8613-ba241f8ef80d)

然后点击「环境变量」, 点击「添加变量」, 设置 `BYPASS_SERVER` 的值如下, 或自己部署的 ByPass 服务地址

```bash
https://bypass.b1ng.chat
```

其他可用的环境变量可查看「[Cloudflare Worker 部署 - 可用环境变量](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-%E9%83%A8%E7%BD%B2#%E5%8F%AF%E7%94%A8%E7%8E%AF%E5%A2%83%E5%8F%98%E9%87%8F)」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/edf7098b-3420-4658-81a6-0f54412be1d4)

然后点击保存并部署, 等待构建部署完成即可


## 4. 设置兼容版本

进入 Pages，依次点击「设置」-> 「函数」 -> 「生产兼容日期」/「预览兼容日期」

![091328fd6d79df2fa63736414495fd2d](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/b9bf20ba-c1f6-4a4f-bba0-50ea9dbae60b)

选择日期大于等于 `2024-04-29` 即可


## 5. 获取访问链接

> [!TIP]
>
> 一共两种方法可以获取访问链接, 任选其一即可

### 5.1 部署页面

在部署完成界面, 会显示对应的访问链接

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/445b9dfc-9a6e-4556-ac99-e8460e97daed)

### 5.2 Workers & Pages 控制台

在 Workers & Pages 控制台找到下面的链接即可

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/d973000d-0e35-4760-ab12-e5763e894486)



## 6. 后续升级

在 Fork 的项目地址中, 点击「Sync Fork」, 等待 Cloudflare Page 自动部署完成后即可

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/16ca803a-fe4b-431e-97b0-f04b8a217220)



## 7. 进阶教程 - 自定义域名

> [!NOTE]
>
> **如果你是小白, 那么就在这停止一切操作**

> [!IMPORTANT]
>
> 请先确保域名绑定至 Cloudflare

在 Workers & Pages 控制台中, 选择「设置自定义域」即可实现自定义域名

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/2a0b143b-4a17-4d3f-9364-17b6fb3c5112)