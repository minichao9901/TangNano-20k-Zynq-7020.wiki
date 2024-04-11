# 配置
* DMA位宽128，burst=64
* CDMA位宽128，burst=64
* BRAM位宽128
* StreamIP位宽128

# DMA执行Bram<-->AXI stream ip的拷贝波形（data witdh=128)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/94d545e0-5ac3-466f-85f7-56e5d8fafaae)
dma：axi_mm2s的波形，这是读bram的接口。可见，当增加了max busrt size后，一次即可传输完成，不用分2次。传输的size=32，与代码的设置值一样，符合预期。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8e630857-e3c2-4bf7-b719-ab4b854bba03)
dma：axis_mm2s的波形，这是往stream_fifo发数据的接口。也是一次busrt传输完成。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/22ee0350-73d2-4074-9383-7e1bb2fbe0f8)
stream data fifo：写fifo的波形和读fifo的波形。可见，axi stream的协议非常简单，只有3个控制信号tvalid/tready/tlast

# CDMA执行Bram<-->Bram的拷贝波形（data witdh=128)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4679ed89-d53a-4e28-975c-be8cd9436de7)
bram：wdata/rdata部分。可以看到，发起了1次传输，每次长度=0x1f（对应32），这个与cdma的burst长度是一样的，因为位宽都是64。