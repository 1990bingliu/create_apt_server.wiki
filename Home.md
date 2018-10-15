# APT是什么
 APT（Advanced Packaging Tool，高级软件包管理工具）

# 搭建apt-get服务器

1.step.1 安装dpkg-dev nginx
```
$ apt-get install dpkg-dev nginx
```

2. step.2 deb包创建仓库

```
$ dpkg-scanpackages debs  /dev/null  | gzip > debs/Packages.gz
```

3. step.3 配置nginx代理
```
       server {
          client_max_body_size 4G;
          listen  8088; 
          server_name  _;
          root /home/mrx/data;
           location / {
              autoindex on; ##显示索引
              autoindex_exact_size on; ##显示大小
              autoindex_localtime on;   ##显示时间
          }
       }
```