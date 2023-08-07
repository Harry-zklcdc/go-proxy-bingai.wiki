### 1. 下载二进制文件
> PS: 如果是arm架构，请自行替换最新版本所对应的文件地址
>
> ${version} 替换为最新版本，eg: v1.11.3

```bash
wget https://github.com/Harry-zklcdc/go-proxy-bingai/releases/download/${version}/go-proxy-bingai-linux-amd64.tar.gz
```


### 2. 解压二进制文件：
```bash
tar -xzvf go-proxy-bingai-linux-amd64.tar.gz
```


### 3. 赋予go-proxy-bingai文件可执行权限：
```bash
chmod +x go-proxy-bingai
```

### 4. 部署
> 以下方式二选一

#### Docker 命令行运行
```bash
docker run -e USER_KievRPSSecAuth=XXXXXXX -v $PWD/go-proxy-bingai:/app/go-proxy-bingai -d -p 8080:8080 --name go-proxy-bingai --restart=always adams549659584/go-proxy-bingai
```

#### Docker Compose 部署
1. 下载文件 `docker-compose.yml`
```bash
wget https://raw.githubusercontent.com/Harry-zklcdc/go-proxy-bingai/master/docker/docker-compose.yml
```
2. 运行
```bash
docker compose up -d
```


### 接下来请参考 [反向代理](/Harry-zklcdc/go-proxy-bingai/wiki/反向代理) 章节