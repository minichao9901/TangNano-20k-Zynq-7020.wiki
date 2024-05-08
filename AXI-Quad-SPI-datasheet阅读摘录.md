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

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/de095015-bd51-4064-aa60-3e14432418e2)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c56b3d8f-fb90-40cb-b5b2-37e7a5242616)

* 6. 关于XIP模式的0xbb/0xeb的执行，需要Flash的QE=1，这需要用户来保证。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/182a911b-6372-4f41-9405-63bc3670d637)

* 7. axi4 burst类型有3种： 它们有什么用途？

AXI4协议中的burst类型定义了在一次burst传输中地址是如何变化的。以下是三种AXI4 burst类型的差别：

1. **FIXED**: （类似于key-hole)
   - 在FIXED burst类型中，地址保持不变。也就是说，所有的数据都在同一个地址上读取或写入。
   - 这种类型的burst主要用于对同一个地址进行连续的读写操作，例如，初始化或测试特定的内存地址。

2. **WRAP**: (类似于circle)
   - WRAP burst类型涉及到在特定的数据块大小后，地址会“wrap around”或“wrap back”到块的起始地址。
   - 例如，如果一个WRAP burst的length是4，并且它从一个特定的地址开始，那么它会连续地读取或写入4个数据块，然后在第四个数据块之后，地址会回到开始的地址，再次开始传输。
   - WRAP burst通常用于需要循环访问数据块的场景。

3. **INCR** (Incremental):
   - INCR是最常见的burst类型，其中每个数据传输后，地址都会递增。
   - 这种类型的burst用于顺序访问内存，其中每个传输的地址都是前一个传输地址的后继。
   - 例如，如果一个INCR burst的length是4，那么它将从起始地址开始，然后每次传输后地址递增，直到完成4次传输。

在AXI4协议中，burst类型对于内存控制器和处理器来说非常重要，因为它们需要知道如何处理和优化数据传输。不同的burst类型适用于不同的应用场景，INCR类型由于其简单性和普遍性，是最常用的类型。而FIXED和WRAP类型则用于特定的应用需求。
