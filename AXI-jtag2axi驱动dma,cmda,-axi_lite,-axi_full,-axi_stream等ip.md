# D1 系统设计
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1a2406a5-2001-44c8-9b7f-187e91ffe1a6)

简化框图

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a060e234-da43-48c7-bce9-9520a8e231c1)

详细框图

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/45197606-6c01-4f38-a64f-f979cc7d8bca)

地址映射图

# D2 目标
* 通过jtag读写axi_lite
* 用cdma搬移数据：axi_full与bram之间相互搬运。通过jtag读取axi_full和bram中的数据进行确认。
* 用dma搬运数据：stream_fifo与bram之间相互搬运。通过jtag读取bram中的数据进行确认。

# D3 通过jtag读写axi_lite
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/52214df3-b5b4-4b85-98e4-365bc2364ceb)

写入全0，读出全0，正确。写入8个连续数据，读出8个连续数据，正确。

# D4 用cdma搬移数据：axi_full与bram之间相互搬运。通过jtag读取axi_full和bram中的数据进行确认。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2953061b-f901-4403-bd62-4856f889e197)

第1步，根据bram地址，将bram填充数据。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7d3c5fc7-d289-4979-8944-668053a7b68e)

第2步，配置cdma的src_addr, dest_addr, trans_len参数。一旦配置了trans_len参数后，立刻启动传输。可以看到结果正确。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/15b6e77a-ea79-45fb-89b3-98eb4d032e80)

这个cdma非常简单，只需要配3个寄存器即可实现传输。寄存器描述如图所示。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/646faaf4-6866-4d33-b356-d072f4da4c35)

读出cdma的寄存器，看看目前的情况。

# D5 用dma搬运数据：stream_fifo与bram之间相互搬运。通过jtag读取bram中的数据进行确认。
用如下命令序列，没有测试成功。按理说应该是可以。
```
mwr 0x41E00018 0xC0000000
mwr 0x41E00048 0xC0001000
mwr 0x41E00028 128
mwr 0x41E00058 128
mrd 0x41E00000 32
mrd 0xC0001000 32
```
