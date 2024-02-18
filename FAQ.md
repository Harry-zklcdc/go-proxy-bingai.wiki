### Q: 正在尝试重新连接...

> **原因:** 对应服务的 `sydney/ChatHub` 接口不可用; 或者使用 CodeSandbox 部署, 并使用 `*.csb.app` 链接访问, 导致带上了一些意料之外的 Cookie 导致无法使用
>
> **解决办法:** 检查对应服务的 `sydney/ChatHub` 接口是否正常; 检查检查Cookie是否填写正确; CodeSandbox 部署请参考 [#338](https://github.com/Harry-zklcdc/go-proxy-bingai/discussions/338) 解决

### Q: Sorry, your network don't support this Feature / 正在尝试连接, 请稍后

> **原因:** 部署服务器IP被封禁, 或对应服务的 `turing/conversation/create` 接口暂时不可用
>
> **解决办法:** 更换部署服务器出口IP; 或部署服务器挂代理 (包括但不限于 `warp-cli`、`v*n`等)

### Q: 很抱歉，你已达到可在 24 小时内发送到必应的邮件限制。请稍后回来查看!

> **原因:** 超出日提问限制次数
>
> **解决办法:** 更换账号, 同时修改对应的Cookie

### Q: 无效域, 请联系管理员后重试 / 人机验证

> **原因:** 触发人机验证
>
> **解决办法:** 配置「[人机验证服务](https://github.com/Harry-zklcdc/go-bingai-pass)」; 或用对应Cookie的账号在 [NewBing](https://new.bing.com/)中提问一次, 即可解锁风控;

### Q: 频繁触发人机验证

> **原因:** 触发风控, 风控包括但不限于IP风险和行为风险 (包括但不限于频繁提问、频繁更换出口IP)
>
> **解决办法:** 使用固定且低风险的可访问NewBing的IP, 配置「[人机验证服务](https://github.com/Harry-zklcdc/go-bingai-pass)」, 避免使用各大IDC (如AWS、Vercel、Cloudflare、HuggingFace等, 不包括Azure) 的IP

### Q: 循环/一直人机验证

> **原因:** 人机验证服务出现问题, 或 Cookie 过期, 或 Cookie 不完整
>
> **解决办法:** 
>
> 1. 检查人机验证服务状态
>
>    F12 控制台中 verify 接口是否正常返回 cct, 如果没有则为人机验证服务出现问题
>
> ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/8dacee29-d7c1-425d-a457-d5a1a495eb22)
>
> 2. 检查账号 Cookie 是否过期
>
>    F12 控制台中 create 接口查看返回值, 如图所示在已填入 Cookie 的情况下即为过期 Cookie, 需要重新获取 Cookie 值并填入
>
> ![image](https://github.com/Harry-zklcdc/go-proxy-bingai/assets/21104213/bcfb035a-ecee-4f0c-b315-90d999f94eaf)

### Q: 如何使用 OpenAI 格式 API

> **原因:** 无
>
> **解决办法:** 查看 [Wiki - BingAPI](https://github.com/Harry-zklcdc/go-proxy-bingai/wiki/BingAPI)

### Q: 如何自动同步代码

> **原因:** 无
>
> **解决办法:** 查看 [PR#31](https://github.com/Harry-zklcdc/go-proxy-bingai/pull/31)