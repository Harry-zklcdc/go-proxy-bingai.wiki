> [!WARNING]
> 2024.02.07 HuggingFace 部署方式已被封杀

> [!NOTE]
>
> 此教程主要是用于部署 BingAI 本体 + 人机验证服务器

## 1. 注册 🤗HuggingFace 账号

具体注册方法请出门右拐隔壁百度 or Google





## 2. 复制空间

登录账户后, 点击下面按钮

[![部署到HuggingFace](https://huggingface.co/datasets/huggingface/badges/raw/main/deploy-on-spaces-md.svg)](https://huggingface.co/spaces/Harry-zklcdc/go-proxy-bingai?duplicate=true&visibility=public)

> [!NOTE]
>
> ### ☝🏻 这是个按钮, ☝🏻 这真的是个按钮



> [!TIP]
>
> 如果你要**单独**部署「[人机验证服务](https://github.com/Harry-zklcdc/go-bingai-pass)」的话, 请点击下面这个按钮
>
> **如果你不知道什么是「人机验证服务」, 那请无视，并接下去操作**
>
> [![部署到HuggingFace](https://huggingface.co/datasets/huggingface/badges/raw/main/deploy-on-spaces-md.svg)](https://huggingface.co/spaces/zklcdc/pass?duplicate=true&visibility=public)


填入`APIKEY`、`CF_ZERO_TRUST_TOKEN`, 然后点击下面的 「Duplicate Space」按钮

> `APIKEY` 自行设置一个值即可, 该值是用于 [BingAPI](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/BingAPI) 的认证
>
> `CF_ZERO_TRUST_TOKEN` 是在进阶教程中使用的, 如果你是小白, 可以不填

![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/5479d7c5-d129-4599-a2d4-d4143a6c5ea9)

接下来会跳转到一个新的地址

<img width="1290" alt="image-20240129194816910" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/de2ce50c-ef98-4c7c-ada9-5156b11d6aeb">

待上面的 「Building」 变成「Running」之后, 即可使用



## 3. 获取空间链接

点击右上角的「三个点」, 然后点击「Embed this Space」

<img width="1290" alt="image-20240129195105123" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/bb381f96-2317-4043-b3f4-b420fbd582c1">
<img width="1290" alt="image-20240129195241664" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/14cded04-1ebf-4ef4-a6c1-0ff8c73aadbb">

出现的链接地址即访问的链接，点击右侧「Copy」按钮, 复制链接，到浏览器打开即可



## 4. 后续升级

点击左上角「Settings」

<img width="1290" alt="image-20240129195426932" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/a5a04700-5a30-4111-b04b-97c2552f9713">

然后往下滑，找到「Factory rebuild」项，点击左侧「Factory rebuild」按钮即可

<img width="1290" alt="image-20240129195531549" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/89cee9c5-b9c9-4e45-a553-65044071a8f6">

> [!TIP]
>
> 如果遇到什么问题, 这个按钮也是万能按钮, 可以试试按下强制重建



## 5. 进阶教程 - 自动更新/定时重启

> [!NOTE]
>
> 如果你已经看完了上面的教程, 想要进一步让 HF Space 可以自动重建、定时重启、自动更新等操作, 可以继续往下操作
>
> **如果你是小白, 那么就在这停止一切操作**

### 获取 `HuggingFace TOKEN`

<img width="1290" alt="image-20240129200924552" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/bb64b309-f130-428e-9b1f-2afa5acfd483">

按图中所示获取

### 自动化设置

打开这个仓库「[https://github.com/Harry-zklcdc/bingai-auto-refresh-hf](https://github.com/Harry-zklcdc/bingai-auto-refresh-hf)」

点击右上角的 Fork 按钮

<img width="1290" alt="image-20240129200252953" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/322ce384-5353-48e4-9fbe-58ae5ee0befa">

等待 Fork 后, 依次点击「Settings」-> 「Secrets and variables」 -> 「Actions」

<img width="1290" alt="image-20240129200510348" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/41d666f2-708e-4c90-bb6d-63695ba2f69b">

然后再依次点击「Secrets」-> 「New repository secret」

<img width="1287" alt="image-20240129200607511" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/a340bb72-a12d-4d1d-98b7-38a4bae23415">

Name 输入 `HF_TOKEN`, Secret 就输入刚才获取的`HuggingFace TOKEN`的值，然后再点击「Add secret」

<img width="1286" alt="image-20240129201248266" src="https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/fb7e8cad-ec11-47fe-908e-1a62cb1629a2">

然后再点击「Variables」, 然后再点击「New repository variable」, **一共要添加三个环境变量**, 分别填入 `COMMIT_EMAIL`、`HF_USERNAME`、`SPACE_NAME`, 分别代表你的邮箱、HuggingFace的用户名、HuggingFace的空间名（如果没改, 就填 go-proxy-bingai）

之后再点击上面的 「Actions」, 点击「启用 Actions」，这样就可以每六个小时自动重建一次了

## 6. 进阶教程 - 自定义域名

查看 [discussions#338](https://github.com/Harry-zklcdc/go-proxy-bingai/discussions/338)