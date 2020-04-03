- [docker cmds]()
- [clean docker env](http://baijiahao.baidu.com/s?id=1603760171088416076&wfr=spider&for=pc)
- [Docker ROS使用](https://blog.csdn.net/huanghaihui_123/article/details/90168975)

#### docker installation
```
$ curl -fsSL https://get.docker.com | bash -s docker --mirror Aliyun

$ sudo groupadd docker
$ sudo usermod -aG docker $USER
$ newgrp docker
```

#### docker commit
```
$ sudo docker commit -m "TF env added" CANTAINER_ID 192.168.103.77:30009/etruck:dev-x86_64-20190703_1900
```
#### docker push
```
$ sudo docker push 192.168.103.77:30009/etruck:dev-x86_64-20190703_1900
```
dev-x86_64-20190703_1900 is a new tag name, 192.168.103.77:30009/etruck is image or repository address