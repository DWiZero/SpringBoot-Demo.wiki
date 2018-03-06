1.root权限
su
2.开启docker服务
service docker start
3.初次运行
docker run -d -p 15672:15672 -p 5672:5672 -e RABBITMQ_DEFAULT_USER=admin -e RABBITMQ_DEFAULT_PASS=admin --name rabbitmq rabbitmq:3-management
(参数说明：-d:后台运行 ； -p:端口映射 ； -e:参数 ； --name:命名容器的名称)
4.停止容器
docker stop {name}
5.重启容器
docker start {name}
6.删除容器
docker rm {name}
7.关闭docker服务
service docker stop
：
docker ps -a
列出最近使用的所有镜像