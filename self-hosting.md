# 提前准备

1. clone 本 git 仓库，进入 git 仓库目录。
2. 确认系统安装有 Python 库 `Requests`，Debian 系其实会自带。
3. 运行 `init_deb.py` 初始化。  
默认只新建 x86_64 表，需要其他架构请修改其中的SQL语句。

# 自建本地 repo
> 参见[Debian 文档](https://wiki.debian.org/DebianRepository/Setup#apt-ftparchive)

## 建立 repo

1. 将 `update_gen.sh` 中 gpg 开头的两行注释。
2. 创建定时任务，定时运行 `update_gen.sh`  
crontab 样例：0 11,15,19 * * * cd [THIS_DIR] && ./update_gen.sh >> ./deb/status.txt

## 添加 repo

> 请根据实际情况进行修改。

```
echo "deb [allow-insecure=yes] file:/path/to/debs ./" | sudo tee /etc/apt/sources.list.d/wcbing.list
```

# 自建在线 repo

## 建立 repo

1. 创建一个**无密码**的 GPG 密钥对，导出 GPG 公钥文件待用。
2. 创建定时任务，定时运行 `update_gen.sh`  
crontab 样例：0 11,15,19 * * * cd [THIS_DIR] && ./update_gen.sh >> ./deb/status.txt

## 发布 repo

这个仓库使用了[扁平仓库格式（Flat Repository Format）](https://wiki.debian.org/DebianRepository/Format#Flat_Repository_Format)。建立好后使用 Web 服务器将 `deb` 目录暴露出去即可。

实际使用中：
- 官网提供的下载链接一般是 CDN 链接，为提升下载速度、减轻自建源压力，建议将这些请求重定向到官网上。
- 部分国内软件下载链接有验证，单纯反代不可以，暂时从自建源下载。
- 国内下载 Github 上的文件时比较慢，可以使用一些 Github 下载加速服务进行代理。

给出两个参考配置。

---

nginx 做文件服务器
- nginx 配置参考：
```nginx
server {
    server_name packages.wcbing.top;
    autoindex on;
    autoindex_exact_size off;
    autoindex_localtime on;
    charset 'utf-8';
    location ~ /.*/(https:/github\.com.*) {
        return 302 https://ghp.ci/$1;
    }
    location ~ /.*/(https?):/(.+/.*) {
        return 302 $1://$2;
    }
    location / { 
        root /packages;
    }
}
```

---

[dufs](https://github.com/sigoden/dufs/) + nginx 反代

- 运行 dufs，可自行注册为服务：
```sh
dufs -p 5001 --render-try-index /packages
```
- nginx 反代配置参考：
```nginx
server {
    server_name packages.wcbing.top;
    location ~ /.*/(https:/github\.com.*) {
        return 302 https://ghp.ci/$1;
    }
    location ~ /.*/(https?):/(.+/.*) {
        return 302 $1://$2;
    }
    location / { 
        proxy_pass http://127.0.0.1:5001;
    }
}
```

## 发布给用户使用

用户使用时通过下面的命令导入配置，先将上一步提到生成的 GPG 公钥导入，再新建软件源配置文件。

> 请根据实际情况进行修改。

```sh
sudo curl -o /etc/apt/keyrings/wcbing.gpg https://packages.wcbing.top/wcbing.gpg
echo "deb [signed-by=/etc/apt/keyrings/wcbing.gpg] https://packages.wcbing.top/deb ./" | sudo tee /etc/apt/sources.list.d/wcbing.list
```