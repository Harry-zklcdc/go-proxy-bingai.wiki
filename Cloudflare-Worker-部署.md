> [!WARNING]
>
> Cloudflare Worker 部署方式无法使用 [BingAPI](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/BingAPI)

## 1. 注册 Cloudflare 账号

具体注册方法请出门右拐隔壁百度 or Google



## 2. 创建 Worker

进入控制面板后, 依次点击 「Worker 和 Pages」-> 「创建应用程序」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/7133f88b-b70e-4d49-807f-77bea03d2c14)

在跳转页面中点击「创建 Worker」

<img width="1291" alt="image-20240129225618243" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/9365d244-3063-47e8-bc19-cd041d42ef9e">

编辑项目名称后, 点击「保存」按钮

> 这个项目名称没写好不用担心, 后面可以修改

<img width="1288" alt="image-20240129225851124" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/16f9a6ef-c9bb-4dd9-bbb2-81577c79ae74">



## 3. 编辑代码

点击「编辑代码」按钮, 进入编辑模式

<img width="1030" alt="image-20240129230000356" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/b9bead5c-cd29-4ddb-a499-987143b9409a">

然后访问 https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/worker.js

点击 「Copy raw file」

<img width="1290" alt="image-20240129230530154" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/5a260ceb-ba00-4f43-baaa-21632c715b7d">

然后返回编辑器中, 全部删除后, 粘贴内容

<img width="1290" alt="image-20240129230823092" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/fa66e84a-4ae4-4505-9cec-5915e4a2931a">

然后修改第 8 行内容为「人机验证服务」地址, 比如

~~~bash
https://zklcdc-pass.hf.space
~~~

效果如下

<img width="1289" alt="image-20240129230938978" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/d84e4073-fc21-4964-b903-66a91bb19812">

然后点击左侧「文件浏览器」, 右键添加文件, 文件名为 `bjs.js`

<img width="1286" alt="image-20240129231110235" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/ca6bfb9a-79fc-47e1-8bed-e4e9041856d2">

<img width="1287" alt="image-20240129231203922" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/8ef9d8cc-fb33-443e-b1fa-8396ca36d104">

接着访问这个网址: https://github.com/Harry-zklcdc/go-proxy-bingai/blob/master/cloudflare/bjs.js, 点击 「Copy raw file」

<img width="1290" alt="image-20240129231314401" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/59bddfdf-1c51-41f8-a6cc-0a43944f8eeb">

将复制的内容保存粘贴至 bjs.js 中, 效果如下

> 这里会出现很多报错, 不用理会即可

<img width="1287" alt="image-20240129231405409" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/fcb56bcf-f6f2-4818-ac2c-8f913899f9cf">

然后点击「保存并部署」即可

<img width="1289" alt="image-20240129231612563" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/8cb0b346-5640-4823-bb03-276001b70d5b">



## 4. 获取访问链接

在 Worker 控制台找到下面的链接即可

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/8fef9dd4-285e-414a-9237-5378e981b96c)



## 5. 进阶教程 - 自定义域名

> [!NOTE]
>
> Cloudflare Worker 提供的域名在中国大陆地区易遭受 DNS 污染导致无法访问，建议绑定域名
>
> **如果你是小白, 那么就在这停止一切操作**

> [!IMPORTANT]
>
> 请先确保域名绑定至 Cloudflare

在Worker 控制台中, 选择「触发器」-> 「添加自定义域」即可实现自定义域名

![d64fcdab4dc44504909cc6faa86ae8a1](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/6f0de2c5-1dd4-4801-b163-6d485836c73d)