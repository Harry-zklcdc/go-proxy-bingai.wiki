### Q: 正在尝试重新连接...
> 原因: 对应服务的 `sydney/ChatHub` 接口不可用
>
> 解决办法: 检查对应服务的 `sydney/ChatHub` 接口是否正常; 检查检查Cookie是否填写正确

### Q: Sorry, your network don't support this Feature
> 原因: 部署服务器IP被封禁
>
> 解决办法: 更换部署服务器出口IP; 或挂代理(包括但不限于 `warp-cli`、`v*n`等)

### Q: 无效域, 请联系管理员后重试
> 原因: 触发人机验证
>
> 解决办法: 参考 [wiki/解决-无效域&人机验证](/Harry-zklcdc/go-proxy-bingai/wiki/解决-无效域&人机验证)
>
> PS: 目前仅可用于 [Cloudflare Worker 部署](/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-部署), 其他部署方式的解决方案请等待简化方法开发完成

### Q: 人机验证
> 原因: 同上
>
> 解决办法: 参考 [wiki/解决-无效域&人机验证](/Harry-zklcdc/go-proxy-bingai/wiki/解决-无效域&人机验证)
>
> PS: 目前仅可用于 [Cloudflare Worker 部署](/Harry-zklcdc/go-proxy-bingai/wiki/Cloudflare-Worker-部署), 其他部署方式的解决方案请等待简化方法开发完成

### Q: 如何自动同步代码
> 原因: 无
>
> 解决办法: 查看 [PR#31](https://github.com/Harry-zklcdc/go-proxy-bingai/pull/31)