# 框图
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/45c66f7d-220d-41ac-a9de-2dc8f62752a2)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c582c8ad-ee70-4ede-a0f0-bb10f52a37d6)

```
# qspi_flash, v3_board, d1-6
set_property -dict {PACKAGE_PIN G18 IOSTANDARD LVCMOS33} [get_ports SPI_PL_ss_io]
set_property -dict {PACKAGE_PIN G17 IOSTANDARD LVCMOS33} [get_ports SPI_PL_sck_io]
set_property -dict {PACKAGE_PIN G15 IOSTANDARD LVCMOS33} [get_ports SPI_PL_io0_io]
set_property -dict {PACKAGE_PIN H17 IOSTANDARD LVCMOS33} [get_ports SPI_PL_io1_io]
set_property -dict {PACKAGE_PIN H16 IOSTANDARD LVCMOS33} [get_ports SPI_PL_io2_io]
set_property -dict {PACKAGE_PIN N15 IOSTANDARD LVCMOS33} [get_ports SPI_PL_io3_io]

#其余不用的输入/输出可以不分配引脚，并避免报错
set_property IOSTANDARD LVCMOS33 [get_ports *]
set_property SEVERITY {Warning} [get_drc_checks NSTD-1]
set_property SEVERITY {Warning} [get_drc_checks RTSTAT-1]
set_property SEVERITY {Warning} [get_drc_checks UCIO-1]

set_property -dict {PACKAGE_PIN U18 IOSTANDARD LVCMOS33} [get_ports Clk]
create_clock -period 20.000 -name sys_clk [get_ports Clk]

set_property -dict {PACKAGE_PIN D18 IOSTANDARD LVCMOS33} [get_ports rst_n]

```

# c程序
```c
/******************************************************************************
*
* Copyright (C) 2009 - 2014 Xilinx, Inc.  All rights reserved.
*
* Permission is hereby granted, free of charge, to any person obtaining a copy
* of this software and associated documentation files (the "Software"), to deal
* in the Software without restriction, including without limitation the rights
* to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
* copies of the Software, and to permit persons to whom the Software is
* furnished to do so, subject to the following conditions:
*
* The above copyright notice and this permission notice shall be included in
* all copies or substantial portions of the Software.
*
* Use of the Software is limited solely to applications:
* (a) running on a Xilinx device, or
* (b) that interact with a Xilinx device through a bus or interconnect.
*
* THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
* IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
* FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL
* XILINX  BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
* WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF
* OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
* SOFTWARE.
*
* Except as contained in this notice, the name of the Xilinx shall not be used
* in advertising or otherwise to promote the sale, use or other dealings in
* this Software without prior written authorization from Xilinx.
*
******************************************************************************/

/*
 * helloworld.c: simple test application
 *
 * This application configures UART 16550 to baud rate 9600.
 * PS7 UART (Zynq) is not initialized by this application, since
 * bootrom/bsp configures it to baud rate 115200
 *
 * ------------------------------------------------
 * | UART TYPE   BAUD RATE                        |
 * ------------------------------------------------
 *   uartns550   9600
 *   uartlite    Configurable only in HW design
 *   ps7_uart    115200 (configured by bootrom/bsp)
 */

#include <stdio.h>
#include "platform.h"
#include "xil_printf.h"
#include "xil_io.h"
#include "sleep.h"

u8 arr8[256];
u16 arr16[256];
u32 arr32[256];

#define CDMA_BASE 0x44A20000
#define QSPI_XIP_BASE 0xC1000000
#define BRAM_BASE 0xC0000000

void loop_read_test()
{
	memcpy(arr8, (void *)QSPI_XIP_BASE,256);
	usleep(100);
	memcpy(arr16, (void *)QSPI_XIP_BASE,256*2);
	usleep(100);
	memcpy(arr32, (void *)QSPI_XIP_BASE,256*4);

	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr8[i]);
	}
	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr16[i]);
	}
	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr32[i]);
	}
}

void loop_read_test2()
{
	for(int i=0; i<256; i++){
		arr8[i]=*(u8 *)(QSPI_XIP_BASE+i);
	}
	usleep(100);
	for(int i=0; i<256; i++){
		arr16[i]=*(u16 *)(QSPI_XIP_BASE+2*i);
	}
	usleep(100);
	for(int i=0; i<256; i++){
		arr32[i]=*(u32 *)(QSPI_XIP_BASE+4*i);
	}

	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr8[i]);
	}
	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr16[i]);
	}
	for(int i=0; i<256; i++){
		xil_printf("%x\r\n", arr32[i]);
	}
}

void wait_for_idle()
{
	u32 tmp;
	while(1){
		tmp=Xil_In32(CDMA_BASE+04);
		if(((tmp>>1)&0x1) == 1){
			break;
		}
	}
}

void cdma_read_test()
{
	//Xil_Out32(CDMA_BASE+0x00, 0x00000020);  //key_hole_wr=1
	Xil_Out32(CDMA_BASE+0x18, QSPI_XIP_BASE);  //src_addr
	Xil_Out32(CDMA_BASE+0x20, (u32)BRAM_BASE);  //dest_addr
	Xil_Out32(CDMA_BASE+0x28, 512);         //burst_length
	wait_for_idle();

	for(int i=0; i<512; i++){
		xil_printf("%d\r\n",Xil_In8(BRAM_BASE+i));
	}
}

int main()
{
    init_platform();

    xil_printf("Hello World\n\r");

    //loop_read_test();
    loop_read_test2();
    //cdma_read_test();

    cleanup_platform();
    return 0;
}

```

# 1线xip结果
* 用memcpy读，u8/u16/u32都不ok。应该是读取的速度太快了。
* 用for循环读取，u32 ok, u8/u16不ok。每次读4bytes。
* 用cdma读取ok，任意长度都可以，1个cs完成整个读。
* 用xsct的mrd读取ok，任意长度都可以。实际拆分为1个一个的读，每次读4bytes。
* 因此建议用u32的for循环读，或者cdma读。这种确实适合于实际程序执行的过程。（比如给microblaze做程序存储器，如果mb没有cache，则是按u32一个一个的读；如果mb有cache，如果不命中，则一次读取一行cache，这就相当于是burst-incr读，cache一行的长度一般是64bytes。可见，它这个Qspi IP，几乎就是给mb执行程序所定制的）
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a2ddc2fe-cee6-40f6-a594-bcfb991fcd55)
这个图是mb的cache配置，可见cache-line长度是可配置，最大16, 也就是64bytes。

## xsct的mrd结果ok
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8c96d627-e965-4776-87ca-8fa6e7b91fbd)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a1208c43-d8e4-410d-a3f2-6d211fb257ca)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/efcc357e-1806-434d-9608-fb3c39d92ea7)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6d16bc4d-bef2-41cd-bf92-3ce310d3f18d)

可以看到mrd读N个，是把它拆分为1个1个的读，相当于是一个for循环。这种读法是正确的。

## cdma读取结果ok
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/136a3cbd-72bb-48ce-8e63-fdbdc2877bd2)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0bcb6365-4570-4e59-9522-3e7c7ee7631f)

可以看到，dma读取任意长度，它是在1个cs里面完成的

## 用memcpy读取是错误的
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8a0e017a-6f1b-4390-8315-c24ca264e961)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/459f3f76-82c3-4b62-b430-11f2c49469b2)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e4a6e515-effb-4eaf-a580-e039b863feff)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fcd7f127-5775-4864-9598-719e22868224)

打印的值不连续。在接口处的波形，cs拆分为多个，每次读32bytes，但是每次的地址增加只有16。也就是存在重复读取。

## 用for循环读取，只有u32是对的，u8/u16是错误的。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0596a679-7cd9-4fde-8c4d-4f1df963c163)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/01aa5591-b4b6-45bb-92a3-b35efeee4c65)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3061089b-6b5f-40ec-b226-bd861f8ca3bd)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/41460eab-78a4-4115-a92f-819fc7e9d071)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/44811ede-1f68-4345-876f-557b6a961670)
这是u8读取
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/29c917eb-3ad8-432a-8193-6b22e3c690ad)
这是u16读取
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d7d41f16-1b64-420f-aa9c-e7370fbb3411)
这是u32读取

可见u8/u16读取，存在重复读取。每次地址只增加1/2，但是读4个。

# 4线xip
* for循环读取，结果不正确，主要表现为地址乱发
* memcpy循环读取，结果不正确，主要表现为地址乱发
* cdma读取，结果不正确，主要是读取的数据跳跃。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/78aa2c7b-af85-4e96-adca-2ed64afe34f2)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3e2a588a-2a76-4fca-86a5-19d0aadff3ef)

 for循环读取，结果不正确，主要表现为地址乱发


![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2ad50173-22a8-4544-a6fc-831cb8056a67)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fc674f74-639c-4961-bd83-a238618c0602)

memcpy循环读取，结果不正确，主要表现为地址乱发

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f624af12-c4c8-42c9-ae90-39a06a9221ea)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6e17dda4-aeba-4dfa-a728-c82cfa8b210e)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/633bc84a-a682-4a40-b23c-c1b0cd8ad35b)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/10699b35-4d77-4e46-b1b5-598d78988abe)

接口处波形正确，因为只发了一次地址。qspi-flash的行为是没有问题的。
内部读取数据和print的结果异常，体现会数据跳跃和循环。
内部抓取ILA波形，发现axi_full总线接口处的rdata就是错误的，顺序是乱的。
Flash的axi_full接口，rready一直是1，感觉这个是有问题的。因为读的速度快，flash获取数据的速度慢。