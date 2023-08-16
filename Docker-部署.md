### 部署
> 以下方式二选一

#### Docker 命令行运行
```bash
docker run -e USER_KievRPSSecAuth=XXXXXXX -d -p 8080:8080 --name go-proxy-bingai --restart=always zklcdc/go-proxy-bingai
```

#### Docker Compose 部署
1. 下载文件 `docker-compose.yml`
```bash
wget https://raw.githubusercontent.com/Harry-zklcdc/go-proxy-bingai/master/docker/docker-compose.yml
```
2. 运行
```bash
docker compose up -d
3. 后续升级
```bash
cd PathToFold # 进入对应文件夹
docker compose pull && docker compose up -d
```
```


### 接下来请参考 [反向代理](/Harry-zklcdc/go-proxy-bingai/wiki/反向代理) 章节