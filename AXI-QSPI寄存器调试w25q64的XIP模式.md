# 说明
* 用了2个AXI Quad SPI核，控制同一个Qspi Flash。这2个QSPI IP，用一个引脚spi_sel来选择
* spi_sel=0，选择Qspi1，用于编程数据，写入Qspi Flash
* spi_sel=1，选择Qspi2，用于XIP模式运行，以存储器映射方式读取Qspi Flash
* 结论：以循环方式执行XIP，波形乱，结果异常。主要是地址都发错了。
* 结论：以CDMA方式执行XIP，波形正常，结果正常。
* 结论：这个AXI QuadSPI的IP，必须以CDMA的方式运行。

# bd设计
* 例程：cdma_gpio_uart_qspi
* z7020+v3扩展版
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dd55013d-c17d-4b10-9efd-f15d66b1a9e8)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ec4fa852-6aed-48ae-bea7-c1b89cc51493)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4a48c36e-9a16-498f-9044-659a15c99789)


# c程序
```c
```


# 波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/619cf3f7-3a5c-4904-8576-fa9ddf5b02d5)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/90348b85-89ec-4930-9add-e674adc53d7a)

以循环方式执行XIP，波形乱，结果异常。主要是地址都发错了。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f2be98b-addf-433a-bb1a-7175c7fdcec6)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5151e2a0-590e-4f6d-b9cb-8ec737704fe2)

以CDMA方式执行XIP，波形正常，结果正常。

# 结论：
这个AXI QuadSPI的IP，必须以CDMA的方式运行。

# 补充说明
* 用xsct执行mrd命令，并不是burst读，而是转换成一个一个的read，因此本质是for read
* 以下是mrd 0x400c000 128读取qspi flash的波形，可以看的很清楚。因此从qspi读取实际是比较慢的，而mrd命令要求立即返回结果，所以实际读不到值。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6fe1e884-e978-4633-b843-6a6dd75c3d35)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f38ca416-02f6-46ee-9aa2-7a5e07ba7770)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8be00048-1d9a-4f14-a809-298448e2bd88)

