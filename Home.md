## 学习
### 其他
- [ ] [XUE - 高效人士的7个习惯](http://xue.alibaba-inc.com/trs/mediaDetail.htm?mediaUid=f1737b57-f340-421d-aeca-0371fa6efb48&icode=xb)
- [ ] [XUE - 在阿里如何做Leader](http://xue.alibaba-inc.com/trs/mediaDetail.htm?spm=a1z39.7393448_102.0.0.TKlw8m&mediaUid=c6b18319-2a8d-44bc-b39e-57974233491e)
- [x] [ATA - 共享双11总结](http://www.atatech.org/articles/46482)
- [ ] [ATA - classloader深入浅出](http://www.atatech.org/articles/33671?commentId=76839#comment-76839)
- [ ] [深入理解JVM内部](http://blog.csdn.net/zhoudaxia/article/details/26454421)

### 架构学习
- [ ] [国际机票平台聚合层](http://twiki.corp.taobao.com/bin/view/Taobao_DP/Ieagl)

### 淘系框架
- [ ] [阿里中间件](http://middleware.alibaba-inc.com/product/productDetail.html?spm=0.0.0.0.DD7fbF&id=28)
- [ ] [HSF原理介绍之provider](http://www.atatech.org/articles/42052)

###　

### JVM问题排查
- [ ] [ATA - Groovy脚本引发的FULLGC问题](http://www.atatech.org/articles/30998)
- [ ] [ATA - 张黑分享](http://www.atatech.org/articles/24804?commentId=49407#comment-49407)
- [ ] [ATA - fullgc](http://www.atatech.org/articles/29716)
- [ ] [内存分析](http://www.tuicool.com/articles/3yMN7z)
- [ ] [ATA - 寒泉子](http://www.atatech.org/articles/27526)
- [ ] [ATA - 线上应用常见问题排查](http://www.atatech.org/articles/32438)
- [x] [ATA - Arthas神器](http://www.atatech.org/articles/46966)
- [x] [ATA - 线上机Load飙高问题排查分享](http://www.atatech.org/articles/32971)
- [x] [ATA - 重启导致的Load飙高的问题分享](http://www.atatech.org/articles/32019/?frm=mail_daily&uid=20072)
- [x] [ATA - 应用fullgc的一个典型问题](http://www.atatech.org/articles/48087/?frm=mail_week)
- [ ] [ATA - 几个必须要读的帖子](http://www.atatech.org/articles/2776)
- [ ] [DZONE - How to AnalyzeJAVAThreadDumps](https://dzone.com/articles/how-analyze-java-thread-dumps)

### 开源框架
- [ ] [REST架构-Apache Wink介绍](http://blog.csdn.net/kimylrong/article/details/7687593)

### 技术Tips
- [ ] [svn迁移git](http://www.atatech.org/articles/35711)
- [ ] [ATA - JAVA服务端开发指南](http://www.atatech.org/articles/48150/?frm=mail_week)

# 常用命令
### JVM问题排查
- jmap使用

```
sudo -u admin -H /opt/taobao/java/bin/jmap -dump:live,format=b,file=/tmp/java.bin `pgrep java` 
```

```
sudo -u admin -H /opt/taobao/java/bin/jmap -dump:format=b,file=/tmp/java.hprof `pgrep -u admin java` 
```

- jstat使用

```
sudo -u admin -H /opt/taobao/java/bin/jstat -gcutil `pgrep java` 1000
```

- jstack使用

```
sudo -u 
```


- ps（查看cpu占用最高的进程）

```
ps H -eo user,pid,ppid,tid,time,%cpu,cmd --sort=%cpu
```

- ps(查看java进程中线程占用情况)

```
ps -eL -o pid,%cpu,lwp | grep -i 25521 | sort -nr -k2 | awk '{printf("%s %s %x\n",$1,$2,$3)}' | head
```

- dstat（查看系统整体情况，cpu,mem,net,dsk）

```
dstat -tcdlnmp
```

- sar (回溯CPU的使用情况)

```
sar -u
```

- gcore（获取当前系统镜像）

```
$ sudo gcore 249271
$ sudo chown keven.yef core.249271
$ sudo chgrp users core.249271
$ /opt/taobao/java/bin/jstack /opt/taobao/java/bin/java core.249271
```


- ls

``` (文件从小到大排序)
ll -Shr
du -sh | sort -n
```

### 线上日志分析
- 【东航线上错误率脚本查询】

```
pgm -A `armory -g iacshost -le -S working_online` "cat /home/admin/iacs/logs/iacs-mu2-book.log |grep -i  bookingResponse |grep -v '<resultCode>0</resultCode>'"|grep return |awk -F '<return>|<inter>' '{print $2}' |sort |uniq -c |sort -nk1 -r
```

- 【分析线上的并发问题】

```
pgm -A `cat iacs.list` "cat /home/admin/iacs/logs/iacs-cc.log | grep 'cc is full'" > iacs-cc-full
```

```
cat iacs-cc-full | grep "cc is full,channel_id" | awk  '{print $9, $10}'  | sort | uniq -c | sort -nk1 -r
```