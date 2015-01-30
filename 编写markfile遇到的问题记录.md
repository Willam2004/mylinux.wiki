###使用vim在编写makefile遇到的一些问题记录：
* 如果提示你"makefile : missing separator"，这个是因为你的command如果是shell的话，需要以tab键为开始。
修改vim的配置，将set expandtab进行注释掉就解决了。这是因为vim将tab转为了空格来表示。
> 引用：http://stackoverflow.com/questions/3315108/makefile-missing-separator


* 可以用:cw等方式查看编译候的错误，

> http://coolshell.cn/articles/11312.html

* makefile教程
写的浅显易懂的。

> http://www.cnblogs.com/liyanwei/archive/2010/04/29/1723931.html

* 如何在vim中执行shell命令
`:!shell`

> http://blog.csdn.net/topgun_chenlingyun/article/details/8013115