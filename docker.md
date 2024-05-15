# 拉取
`docker pull magichousetop/holiday:2.0.0-docker` 
# 运行
`docker run -p8080:8001 --name holiday --link mysql:db magichousetop/holiday:2.0.0-docker -d`
## 需要配合MySQL使用 

mysql 默认用户名密码 root:root

mysql host db

link 中的"mysql"既你的mysql的容器名称 

或者更简单的 [使用容器(docker-compose)运行](https://github.com/Haoshenqi0123/holiday/wiki/%E4%BD%BF%E7%94%A8%E5%AE%B9%E5%99%A8%E8%BF%90%E8%A1%8C)