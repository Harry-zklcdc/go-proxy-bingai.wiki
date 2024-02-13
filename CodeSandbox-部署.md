# CodeSandbox 部署

## 1. 注册 CodeSandbox 账号

具体注册方法请出门右拐隔壁百度 or Google



## 2. 部署项目

登录账户后, 点击下面按钮

[![Edit BingAI](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/p/devbox/github/Harry-zklcdc/go-proxy-bingai/tree/master?import=true)

> [!NOTE]
>
> ### ☝🏻 这是个按钮, ☝🏻 这真的是个按钮

> [!TIP]
>
> 如果你要部署「[人机验证服务](https://github.com/Harry-zklcdc/go-bingai-pass)」的话, 请点击下面这个按钮
>
> **如果你不知道什么是「人机验证服务」, 那请无视, 并接下去操作**
>
> [![Edit BingAI](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/p/devbox/github/Harry-zklcdc/go-bingai-pass/tree/main?import=true)



进入页面后, 一路点击右下方的「Next」按钮

![image-20240213193718904](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/07bdf53b-059a-47f6-94d4-d8dddeff9215)

注意, 在第三步的时候, 如果需要配置环境变量（例如：`CF_ZERO_TRUST_TOKEN`）的话, 可以在这一步的时候配置, 或者按照「[配置环境变量](#5-进阶教程---配置环境变量)」章节配置

![image-20240213193918506](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/88f4c581-dd8b-4dc3-bc39-01624ba4eaa8)

在最后一步时, 点击「Apply and start」按钮

![image-20240213194117777](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/d8e5c9a5-c56b-4b82-839b-1a1f453a960b)

等待构建完成即可

![image-20240213194216686](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/027957d0-b770-4bee-bb38-bb30cbc3d2ec)





## 3. 获取访问链接

等待构建完成后，点击「+」号，然后点击「Preview: 8080」

![image-20240130160207861](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/0138109a-1e13-4a98-a8c6-e81dc7b52700)

图中输入框所示即为访问链接

![image-20240130160245926](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/270d7cd5-6db1-4695-8999-71adca04e9ae)



## 4. 后续升级

从 CodeSandbox 控制台中进入项目

点击左上角 「CodeSandbox」图标, 然后点击「Restart Devbox」, 等待构建完成即可更新

![image-20240213194448246](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/82fde1e8-fb88-47c6-89c3-fe27d0d9c4d1)



## 5. 进阶教程 - 配置环境变量

依次点击 左上角 「CodeSandbox」图标 ->「Restart Devbox」-> 「Settings」-> 「Env Variables」

![image-20240213194638356](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/a7b5c448-8b18-41cb-8be1-52df569280fd)

![image-20240213194736588](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/33bfc7fe-0ec9-41ea-9aad-977319c6beca)

保存之后，重启 Devbox 即可完成配置

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/ad9b7899-1557-4c32-b0b1-ef3d71fe5474)



## 6. 进阶教程 - 自定义域名

查看 [discussions#338](https://github.com/Harry-zklcdc/go-proxy-bingai/discussions/338)