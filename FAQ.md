### Q: 正在尝试重新连接...
> **原因:** 对应服务的 `sydney/ChatHub` 接口不可用
>
> **解决办法:** 检查对应服务的 `sydney/ChatHub` 接口是否正常; 检查检查Cookie是否填写正确

### Q: Sorry, your network don't support this Feature / 正在尝试连接, 请稍后
> **原因:** 部署服务器IP被封禁, 或对应服务的 `turing/conversation/create` 接口暂时不可用
>
> **解决办法:** 更换部署服务器出口IP; 或部署服务器挂代理 (包括但不限于 `warp-cli`、`v*n`等)

### Q: 无效域, 请联系管理员后重试 / 人机验证
> **原因:** 触发人机验证
>
> **解决办法:** 用对应Cookie的账号在 [NewBing](https://new.bing.com)中提问一次, 即可解锁风控; 或参考 [wiki/解决-无效域&人机验证](/Harry-zklcdc/go-proxy-bingai/wiki/解决-无效域&人机验证)
>
> **PS:** 后者目前仅可用于 [Cloudflare Worker 部署](/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-部署), 其他部署方式的解决方案请等待简化方法开发完成

### Q: 很抱歉，你已达到可在 24 小时内发送到必应的邮件限制。请稍后回来查看!
> **原因:** 超出日提问限制次数
> 
> **解决办法:** 更换账号, 同时修改对应的Cookie

### Q: 频繁触发人机验证
> **原因:** 触发风控, 风控包括但不限于IP风险和行为风险 (包括但不限于频繁提问、频繁更换出口IP)
> 
> **解决办法:** 使用固定且低风险的可访问NewBing的IP, 避免使用各大IDC (如AWS、Vercel、Cloudflare、HuggingFace等, 不包括Azure) 的IP

### Q: 如何自动同步代码
> **原因:** 无
>
> **解决办法:** 查看 [PR#31](https://github.com/Harry-zklcdc/go-proxy-bingai/pull/31)