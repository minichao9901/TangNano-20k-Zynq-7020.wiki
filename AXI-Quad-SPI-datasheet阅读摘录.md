* 1. 关于fifo，注意xip模式下固定为64, 位宽是32bit，因此容量是256bytes 
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/80c02b14-7d15-48a3-b85d-d218f09d2c20)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/28ed4ae1-1955-4b4d-a387-976b9c4c2ea0)

* 2. xip模式下的3个读命令0x0b/0xbb/0xeb
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/26f0c135-b4f5-414f-86b9-713ef6f426c2)

* 3. AXI-Full接口的Burst-type有3种
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1cc410ca-fe62-459e-8555-a3cce4dd2438)

* 4. Enhanced Mode的AXI-Full接口，DTR/DRR寄存器可以以32bits访问，支持Fixed Burst。适合CDMA读写。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3bd35efb-8316-4b15-9975-b3e440eda4cd)

* 5. 关于ss的控制：默认是手动控制，通过写SPISSR寄存器来控制。也可以自动控制，SPICR寄存器中一个bit配置位。关于SPI时钟，master模式是1/2，slave模式是1/4

手动控制SS输出：在默认模式下，可以通过写入SPISSR寄存器的数据来手动控制SS输出。当主设备被启用时，这个输出会直接显示在SS输出上。此模式仅适用于外部从设备。
自动SS输出：可以选择一个可选操作，其中SS输出由主设备在每次8位字符传输时自动翻转，通过SPICR寄存器中的位来控制。
最大SPI时钟速率：在主模式下，SPI时钟速率可高达AXI时钟速率的一半；在从模式下，可高达AXI时钟速率的四分之一。在从模式下配置时，需要AXI和外部时钟信号对齐。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c56b3d8f-fb90-40cb-b5b2-37e7a5242616)
