测试工具：http_load

测试环境：centos 7.3 虚拟机、intel core i7 四核 
## 关于libco版web服务器的测试
1. 测试协程数
进程数：8    并发量600   时间30s

![测试协程数][1]

2. 测进程数
协程数：50  并发：600  时间：30s

![测进程数][2]

结论：最优状态：协程数：50，进程数：32，每秒响应请求：大约2.7w。

## 对比测试多种web服务器

统计数据为：每秒响应请求数

![web服务器性能对比][3]



![web服务器性能对比][4]

结论：nginx平均每秒响应次数为3w，libco版web服务器为2.73w，差距每秒2.7k，其他版本与libco版仍有一定差距。


  [1]: http://ooj9ujiud.bkt.clouddn.com/1503057224123.jpg
  [2]: http://ooj9ujiud.bkt.clouddn.com/1503057309891.jpg
  [3]: http://ooj9ujiud.bkt.clouddn.com/1503057430334.jpg
  [4]: http://ooj9ujiud.bkt.clouddn.com/1503057453353.jpg