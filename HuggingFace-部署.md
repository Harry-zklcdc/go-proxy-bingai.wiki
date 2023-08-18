## 0. 阅读前警告（想让连接长寿一点的都好好看！）：

# **希望你永远看不见我讲的内容！**

> 1. Docker**易崩溃**，可能要**重启**。
> 2. 如果你出现了**奇怪的错误**，**先回忆一下步骤做对了吗**。
> 3. 不知道什么时候会被封，大家贴出来自己部署的，共享一下，咱不要注册太多，多了微软封这个服务！

## 0.5. 一键部署

> 点击下方按钮，可以直接跳过步骤2、3

[![image](https://camo.githubusercontent.com/ba70ca1f05c27211bd0c30f9ff4f4232d9855a94a0941fa2a40a38b736b60c26/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f2545372538322542392545352538372542422545392538332541382545372542442542322d2546302539462541342539372d666666)](https://huggingface.co/login?next=%2Fspaces%2Fdongsiqie%2Fbing%3Fduplicate%3Dtrue%26visibility%3Dpublic)

## 1. 注册：

1.打开[这个网址](https://huggingface.co/)

2.右上角`sign up`；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/4058725c-0205-44ad-857a-645b4fe91883)

3.填写一个能查收邮件的邮箱；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/57225b02-416a-460e-a9e5-badcaa272e72)

4.填写信息：
    

> * `Username`：用户名**（必填）**；
> * `Full name`：全名**（必填）**；
> * `Avatar`：头像（下面的是上传图片文件）；
> * `GitHub username`：GitHub用户名；
> * `Homepage`：个人网站或博客地址；
> * `Twitter username`：推特用户名；
> * `Research interests`：感兴趣的研究方向；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/b4eca849-ad83-4534-be5e-22adb64e9359)

5.查收邮件，完成账户激活

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/cb30350c-8dd2-4552-a12b-fae5bb0c35ff)

（完成后会有条绿色横幅告诉你成功了）。

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/e72dd8e7-e9b7-4aa5-9724-07082165f49a)
## 2. 建立Space：

1.点击上栏`Space`

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/4d441f9d-72b0-42ee-8c68-1197a8405f16)

2.右方`New Space`

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/70f2dff8-4c80-4ebc-b6b5-70a88945db81)

3.参建以下要求建立：

> 1. `Space Name`填写你自己想要的名称；
> 2. `License`输入`mit`；
> 3. `Select the Space SDK`选`Docker`，`Choose a Docker template`选`Blank`
> 4. `Space Hardware`下的`Public`和`Private`：
>
>   * `Public`——不在你组织或未登录的人能访问你的Space（公用）。
>   * `Private`——不在你组织或未登录的人不能能访问你的Space（私有）。
>
> 5. 点`Create Space`。
>
> ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/4c156a60-7ba2-4401-9cc1-13dea73298b4)
>
> ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/fc84c771-01ab-4924-ba90-cb50b4db3e46)
>
> ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/77796245-c23e-43dd-bbfa-0f53e53fdc51)

## 3. 部署Dockerfile

1.下滑，有个**create**，点击一下；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/1a357a8b-0c51-48f1-9117-2b8f867f79b9)

2.在打开的页面的文本编辑器里输入以下内容：

   ```dockerfile
# Build Stage
# 使用 golang:alpine 作为构建阶段的基础镜像
FROM golang:alpine AS builder

# 添加 git，以便之后能从GitHub克隆项目
RUN apk --no-cache add git

# 从 GitHub 克隆 go-proxy-bingai 项目到 /workspace/app 目录下
RUN git clone https://github.com/Harry-zklcdc/go-proxy-bingai.git /workspace/app

# 设置工作目录为之前克隆的项目目录
WORKDIR /workspace/app

# 编译 go 项目。-ldflags="-s -w" 是为了减少编译后的二进制大小
RUN go build -ldflags="-s -w" -tags netgo -trimpath -o go-proxy-bingai main.go

# Runtime Stage
# 使用轻量级的 alpine 镜像作为运行时的基础镜像
FROM alpine

# 设置工作目录
WORKDIR /workspace/app

# 从构建阶段复制编译后的二进制文件到运行时镜像中
COPY --from=builder /workspace/app/go-proxy-bingai .

# 设置环境变量——Cookies"_U"，此处为随机字符
ENV Go_Proxy_BingAI_USER_TOKEN_1="kJs8hD92ncMzLaoQWYtX5rG6bE3fZ4iO"

# 暴露8080端口
EXPOSE 8080

# 容器启动时运行的命令
CMD ["/workspace/app/go-proxy-bingai"]
   ```

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/12717b9c-679c-403e-b317-b47ed8a994cb)

3.底下点击按钮**Commit new file to** `main`

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/63591c39-02a9-4ac6-89c6-d988e13c8379)

4.**不要**等待部署完成，接着点击上方的`Files`；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/3610a46d-bc8a-4079-950f-ee13addd5b81)

5.点击`Readme.md`；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/3610a46d-bc8a-4079-950f-ee13addd5b81)

6.点工具栏（文本编辑器框上的）`Edit`；

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/1d03e110-d33e-4050-a2a4-e77960a0ba41)

7.在`license: mit`后回车输入（或复制）：

   ```
app_port: 8080
   ```

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/cf199ed4-a1f8-4ebe-8af2-222f76a7e29b)

8.底下点击按钮**Commit new file to** `main`

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/1674e1c4-a4c7-45af-be7b-a5481b91d6e4)

## 4. 验证成功OR失败

1. 观察你的页面上有没有以下图标之一：

>   ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/26365d8a-7af3-4d32-9bfd-0211b6da9a7d)——**祝贺你，成功了！**
>
>   ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/715184de-e460-4841-87df-99b400316816)——**等一会，稍安勿躁，还没部署完！不行的话，看看你的`readme.md`填写对了吗？**
>
>   **No application file**——**dockerfile忘记保存了吧？**
>
>   **Build error**或 **Runtime error**——**出错了，检查dockerfile是否多了回车！**

## 5. 获取地址（`Public`专享）

1.点击上栏的`App`，进入APP主界面。

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/fdf7b3ea-8037-4b60-bf4b-258e183efd95)

2.点上面的三个点（更多），然后再点 `Embed this Space`

![447a92062370eec9dbdf1c92950db7f7](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/38e636da-e076-4fda-af04-374711b5376c)

3.记下网址，大改长这样：

![ef3a830474b45f33c40a563875c6d257](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/43a660db-8661-4e64-8632-f5155b6e27f6)

#### https://你的名字-Space名称.hf.space

## 6. 重新部署

> 可以用于重新部署、更换IP、更新升级等

1. 点上面三个点（更多）, 然后点 `Settings`

![51400ead05a9f54e47ad26153d2d5110](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/ba9ebebb-6954-4ca9-b7b8-b058a4bcf21f)

2. 点击 `Factory reboot`

![fa7cf5aafe401e14a2d564cc163cb702](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/959c1fe2-4494-4434-bddc-3353452edca8)


## 感谢

[@laogou717](https://github.com/laogou717) 提出方法 B站主页: [Link](https://space.bilibili.com/46377861) 博客: [Link](https://www.laogou717.com/)

[@MkStoler](https://github.com/MkStoler) 总结此方法

[@yangjianchuan](https://github.com/yangjianchuan) 完善此教程
