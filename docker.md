# 拉取
`docker pull magichousetop/holiday`
# 运行
`docker run -p8080:8001 --name holiday --link mysql:db.host magichousetop/holiday -d`
## 需要配合MySQL使用 

mysql 默认用户名密码 root:magichouse

mysql host db.host

link 中的"mysql"既你的mysql的容器名称 

# docker file
[docker file](https://github.com/Haoshenqi0123/holiday/blob/develope/Dockerfile)