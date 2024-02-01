# 推荐的方法（其它方法都不太行）
原子的例程中，“基于UDP的远程qspi flash更新实验”，这一章节的方法是非常正确可行的。可以用于TCP和UDP例程。
它的方法如下： 
## 先创建一个demo例程，用官方的lwip tcp perf server模板。注意对于z7nano的reltek网卡有问题，需要修改如下文件才能联网。

<img width="394" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b276f692-78c1-4ca6-a8df-bd736c3a77f6">

<img width="960" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c1ed4688-3dd9-4dc4-a52c-edcf0b4463f1">

## 运行该例程，确认可以正确运行。（需要保证电脑端和zynq端的ip在一个网段，如果不一致需要修改为一致）

<img width="317" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d64e3d79-3815-46ca-b447-082f4995d5d9">
<img width="277" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dfe15e5f-810b-48aa-a466-5ce9f1112657">

## 修改demo例程，将src文件夹的文件只保留lscript.ld, README.txt, Xilinx.spec，其余都删掉。然后从原子的tcp/udp例程中的src文件夹下复制所有文件到刚才的src文件夹中（粘贴的时候，选择跳过lscript.ld, README.txt, Xilinx.spec）。这个的目的是，只用官方例程的lwip的配置，应用程序用我们自己。

<img width="901" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fb2e99eb-a42d-470a-86f9-31916a0baad9">

## 重新编译烧录

<img width="239" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/45082e85-3802-4e81-93e6-3f0052e6173e">
<img width="227" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/653bd52f-f89b-49c2-b672-d92c92ed3499">

<img width="351" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/94649666-f7dc-4bd4-96a9-718004c94857">

可见QSPI已经初始化，网络可以连上。

## 说明：
这个地方有些不稳定。在小主机上连接的时候，有时候连不上，反复尝试上电/复位好几遍才能连上。当连不上的时候，可以先测试一下echo例程和tcp/udp perf例程，这是demo例程，确保它能够通，然后再运行tcp/udp烧录qspi flash例程。

## 做了一个很有意思的实验：tcp和udp例程相互烧录
### 1)通过tcp烧录udp
#### 首先jtag模式烧入tcp_load_flash例程，然后通过网络把udp_load_flash例程的BOOT.bin文件烧入Flash。可见烧录成功。
<img width="732" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9774f671-8fb1-4f53-8f84-291e851703cc">

#### 然后将z7nano跳线帽置于qspi模式, 上电按复位键。输出如下，卡住了，不能继续。原因不详。
<img width="414" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/382a94b9-b104-43bf-8f4e-a1b53e1e1305">

### 2)通过udp烧录tcp
#### 首先jtag模式烧入udp_load_flash例程，然后通过网络把tcp_load_flash例程的BOOT.bin文件烧入Flash。可见烧录成功。
<img width="848" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/cd65e423-5293-4030-bad4-d365611b7f7b">

#### 然后将z7nano跳线帽置于qspi模式, 上电按复位键。输出如下，卡住了，不能继续。原因不详。
<img width="414" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/af743908-7137-43d5-baae-7a4defdd9914">
