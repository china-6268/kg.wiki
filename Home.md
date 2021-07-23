安装 es docker <br>
docker pull docker.elastic.co/elasticsearch/elasticsearch:7.13.3<br>
参考安装配置kibana<br>
https://www.elastic.co/guide/en/kibana/current/docker.html<br>
## create docker on MacOs M1
Build from Dockerfile<br>
![Build_from_Dockerfile](https://raw.githubusercontent.com/china-6268/kg/master/src/main/resources/images/Build_from_Dokerfile.png)<br>
如上图dockerfile示例<br>
第一行，基本哪个image，如果不想基于任何iamge，可以填 FROM scratch（所有镜像文件的祖先类）<br>
第二行，标识，比如作者是谁<br>
第三行，在这个image之上运行的命令<br> 
第四行，对外暴露的端口<br>
第五行，起点，程序入口，这里是启动redis-ser<br>
参看[Dockerfile笔记](https://www.docker.org.cn/dockerppt/114.html)