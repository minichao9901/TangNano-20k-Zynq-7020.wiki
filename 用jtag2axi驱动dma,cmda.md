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