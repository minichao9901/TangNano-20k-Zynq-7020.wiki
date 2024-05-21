# 参考文章
https://support.xilinx.com/s/article/000036208?language=zh_CN
这一篇写的非常好

https://www.cnblogs.com/milianke/p/17693804.html
这个是米联客的，写的也不错。

https://blog.51cto.com/zhangsz0516/6103252
这篇文章，讲解固化过程中遇到的bug的。我也遇到了。

# mb+mig小系统生成：
## 时钟方案1, 用一个mmcm产生100MHz+200MHz, 100MHz给mb, 200MHz给mig。注意quadspi的配置，mx25系列是macronix公司
## bd的创建流程：clock_wizard-->mb-->mig-->uartlite+quadspi
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6aa0a254-f9ec-4ce2-99b5-4c95f1537dd0)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d8af6312-93bd-42ea-8976-f76d012d62ff)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/65ad520a-97a7-412c-a1ed-31584f27e632)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a218f996-1408-464d-86fd-c909ba0ddcd7)

## 注意引脚分配，quadspi也需要分配引脚
```
create_clock -period 20.000 -name clk [get_ports clk]
set_property -dict {PACKAGE_PIN G22 IOSTANDARD LVCMOS33} [get_ports clk]
set_property -dict {PACKAGE_PIN D26 IOSTANDARD LVCMOS33} [get_ports rst_n]

set_property -dict {PACKAGE_PIN B20 IOSTANDARD LVCMOS33} [get_ports uart_rtl_0_rxd]
set_property -dict {PACKAGE_PIN C22 IOSTANDARD LVCMOS33} [get_ports uart_rtl_0_txd]

set_property -dict {PACKAGE_PIN C23 IOSTANDARD LVCMOS33} [get_ports spi_rtl_0_ss_io]
set_property -dict {PACKAGE_PIN B24 IOSTANDARD LVCMOS33} [get_ports spi_rtl_0_io0_io]
set_property -dict {PACKAGE_PIN A25 IOSTANDARD LVCMOS33} [get_ports spi_rtl_0_io1_io]
set_property -dict {PACKAGE_PIN B22 IOSTANDARD LVCMOS33} [get_ports spi_rtl_0_io2_io]
set_property -dict {PACKAGE_PIN A22 IOSTANDARD LVCMOS33} [get_ports spi_rtl_0_io3_io]

set_property BITSTREAM.CONFIG.SPI_BUSWIDTH 4 [current_design]
set_property CONFIG_MODE SPIx4 [current_design]
set_property BITSTREAM.CONFIG.CONFIGRATE 50 [current_design]
set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]
set_property BITSTREAM.CONFIG.UNUSEDPIN Pullup [current_design]
set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]
```

# 程序与固化
## 情形1：程序在local-memory中运行，可以按照传统方案直接固化（这个时候quadspi其实是不需要的）。固化后可以正常运行。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/39d2f3c8-efba-4479-91a8-6446e634787a)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b9327ee7-10c7-45c2-ac19-28fadfb9c60c)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ece4987c-eb07-40ad-ba6f-786afd312bb5)

## 情形2：程序在ddr3中运行，如果按传统方案固化，报错如下。这种情况必须手动创建bootloader，并借助于quadspi
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c4b9ae49-db1e-4d0b-ae31-74a0dbdb7aae)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d4b0f2cc-0162-452b-a4b8-d36044014a5c)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e19710d0-ec09-4541-a05e-60fbc7cc0fb1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/468a8c94-2469-4624-86af-ba23e92703b6)
注意需要创建一个bootloader工程。先用bootloader.elf生成download.bit

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/af8217a1-ceaf-4002-bef6-a0a6a9c0f8c7)
先将bootloader程序烧录到flash中，运行看效果。




# mb+mig小系统生成：
## 时钟方案2, 用一个mmcm产生200MHz, 200MHz给mig, mig选择400MHz工作频率，输出ui_clk为100MHz给mb使用
## bd的创建流程：clock_wizard-->mig-->mb-->uartlite+quadspi
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d60f7623-2228-44c7-b70f-f5e2f139434a)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/64dd4bee-cf44-494e-9284-c1c779d09caf)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5947eac9-8bda-485b-b933-903c2dddb565)
## 运行效果ok
## 

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d69e97e7-8545-4a94-8a41-df8c95a9d1cc)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/afd3faa8-c529-40b2-8ce9-cd3e15ca05fa)
