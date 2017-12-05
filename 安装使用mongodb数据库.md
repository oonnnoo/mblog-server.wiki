## 服务端安装
```
sudo docker pull mongo:3.5

sudo docker run -p 27017:27017 -v $PWD/db:/data/db -d mongo:3.5
```

>  下载缓慢可以使用阿里的镜像，这是我在网上随便找的一个前缀地址
>
> `sudo docker pull pee6w651.mirror.aliyuncs.com/library/mongo:3.5`

## 客户端工具
可以使用Robo 3T (也就是Robomongo) 

可以到官网下载 https://robomongo.org/