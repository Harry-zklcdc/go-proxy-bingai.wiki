## ⚠️ 注意

> [!WARNING]
> Azure 应用服务每天有使用限额, 在「应用程序服务」找到对应的应用进入后点击「配额」即可查看剩余额度
>
> 当日额度用完之后无法继续使用, 等待至第二天（0:00 UTC）刷新后可继续访问

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/8507149a-90cc-4a75-9443-b4b191350d5f)

---

## 1. 注册 Azure 账号

具体注册方法请出门右拐隔壁百度 or Google

> [!NOTE]
>
> 需要「绑定信用卡」或者「学生认证」以使用免费账号



## 2. 部署配置

进入 [Azure 控制面板](https://portal.azure.com/)

在上方搜索栏中输入「应用程序服务」, 点击并进入

![image-20240213201755351](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/5de84580-aa0d-4f56-922e-9a47657fddc5)

然后依次点击「创建」-> 「Web 应用」

![image-20240213201917535](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/75258d14-431d-4fe8-acf4-64d883b01ce7)

然后按照下图的选项填入对应的内容, 没有选中的可以自定义

![image-20240213202630784](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/aa3e714a-2c0b-41fa-bdbc-2796c9ec0ee4)

![image-20240213202726312](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/22ad0a79-0ed5-4374-833b-fc52a1cb007e)

接着点击创建, 等待资源创建完成进入下一步



## 3. 配置环境变量

在「应用程序服务」找到对应的应用进入

依次点击「配置」-> 「新应用程序设置」

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/50b117d4-3933-4f74-b4db-830c6874ab62)

输入下面的三组组内容, 如下所示

```bash
WEBSITES_PORT=8080
PASS_TIMEOUT=8
CF_ZERO_TRUST_TOKEN=xxx    # 必填, 用于「进阶教程 - 自定义域名」, 如果没有填入随机字符串
```

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/e379048d-d643-4139-b3fd-b19c37f03c50)

![image-20240213203620169](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/d0199253-ce57-4f4f-b22b-f80408fbc8b9)

![image-20240213204127769](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/0ee4651f-98fa-4da3-ada3-05f436c03cd9)

![image-20240213204153724](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/7a013aa5-06af-497b-8958-0ddf3c123238)

然后点击「保存」

![image-20240213203705327](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/77510251-839b-46c3-b97c-e990f42a99da)

![image-20240213203729401](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/001e6a79-61f5-4f75-ac89-25920ed6f151)



## 4. 获取访问链接

在「应用程序服务」找到对应的应用进入

依次点击「概述」-> 「默认域」

> [!NOTE]
>
> 第一次访问的时候会有点慢, 因为 Azure 应用服务会在有访问之后才开始部署, 等待部署完成即可

![image-20240213203832664](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/1b7dd5e4-573e-4836-afe4-eb7b668da714)

访问效果如下图所示

![image-20240213204537072](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/0420e019-bb05-4827-bb3b-7b69e5cf1c9d)



## 5. 后续升级

在「应用程序服务」找到对应的应用进入

依次点击「概述」-> 「重启」

![image-20240213205308705](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/70242574-d759-47fa-b950-d55c375b0cdb)



## 6. 进阶教程 - 自定义域名

具体操作查看 [discussions#338](https://github.com/Harry-zklcdc/go-proxy-bingai/discussions/338)

> [!NOTE]
>
> 配置 `CF_ZERO_TRUST_TOKEN` 环境变量为对应的 Token , 重启应用即可
