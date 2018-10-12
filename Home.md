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
