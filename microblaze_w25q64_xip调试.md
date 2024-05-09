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

u8 arr8[256];
u16 arr16[256];
u32 arr32[256];

#define CDMA_BASE 0x44A20000
#define QSPI_XIP_BASE 0xC1000000
#define BRAM_BASE 0xC0000000

void loop_read_test()
{
	memcpy(arr8, (void *)QSPI_XIP_BASE,256);
	memcpy(arr16, (void *)QSPI_XIP_BASE,256*2);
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

    loop_read_test();
    cdma_read_test();

    cleanup_platform();
    return 0;
}

```

# 1线xip结果
* 用for循环读，u8/u16/u32都ok
* 用cdma读取ok
* 任意长度读取都ok
* 用xsct的mrd读取ok，任意长度都可以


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