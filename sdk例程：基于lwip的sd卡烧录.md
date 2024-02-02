# 说明
* 此实验，与lwip_tcp_load_qspi非常相同。只是把其中的烧录换成sd卡。
* 参考了知乎上的一篇文章做的。源代码也存在了本仓库中。
* 基本方法：首先创建lwip_tcp_server_perf的demo例程，注意z7nano要更换xemacpsif_physpeed.c文件。确认这个demo例程可以运行。然后替换main.c, 增加remote_update.c，remote_update.h文件，就可以了。
* 运行结果如下，正确。
![1](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c1383a02-301b-4980-88f2-60d8738a31e9)
![2](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f969cb7a-2ac5-430e-9991-b7854ab9970c)

* 补充说明：原程序好像只能传BOOT.bin，如果传入bmp图片，结果也是BOOT.bin。还没有仔细阅读原程序。
