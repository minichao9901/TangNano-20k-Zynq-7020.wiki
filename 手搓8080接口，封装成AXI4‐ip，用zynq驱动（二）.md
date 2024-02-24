# 手搓8080接口，封装成AXI4-ip，用zynq驱动（二）
# 1)用zynq驱动之模块设计
<img width="637" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/47de8826-12d0-4182-8376-f815696ff5c3">

# 8)引脚约束
```
create_clock -period 20.000 -name sys_clk [get_ports sys_clk]
set_property -dict {PACKAGE_PIN N18 IOSTANDARD LVCMOS33} [get_ports sys_clk]
set_property -dict {PACKAGE_PIN P14 IOSTANDARD LVCMOS33} [get_ports sys_rst_n]

# GPIO2 fmc_8080_st7796
set_property -dict {PACKAGE_PIN H15 IOSTANDARD LVCMOS33} [get_ports {im[2]}]
set_property -dict {PACKAGE_PIN G15 IOSTANDARD LVCMOS33} [get_ports {im[1]}]
set_property -dict {PACKAGE_PIN F16 IOSTANDARD LVCMOS33} [get_ports {im[0]}]

set_property -dict {PACKAGE_PIN G17 IOSTANDARD LVCMOS33} [get_ports {dout[15]}]
set_property -dict {PACKAGE_PIN G18 IOSTANDARD LVCMOS33} [get_ports {dout[14]}]
set_property -dict {PACKAGE_PIN H16 IOSTANDARD LVCMOS33} [get_ports {dout[13]}]
set_property -dict {PACKAGE_PIN H17 IOSTANDARD LVCMOS33} [get_ports {dout[12]}]
set_property -dict {PACKAGE_PIN B19 IOSTANDARD LVCMOS33} [get_ports {dout[11]}]
set_property -dict {PACKAGE_PIN A20 IOSTANDARD LVCMOS33} [get_ports {dout[10]}]
set_property -dict {PACKAGE_PIN C20 IOSTANDARD LVCMOS33} [get_ports {dout[9]}]
set_property -dict {PACKAGE_PIN B20 IOSTANDARD LVCMOS33} [get_ports {dout[8]}]
set_property -dict {PACKAGE_PIN D19 IOSTANDARD LVCMOS33} [get_ports {dout[7]}]
set_property -dict {PACKAGE_PIN D20 IOSTANDARD LVCMOS33} [get_ports {dout[6]}]
set_property -dict {PACKAGE_PIN J18 IOSTANDARD LVCMOS33} [get_ports {dout[5]}]
set_property -dict {PACKAGE_PIN H18 IOSTANDARD LVCMOS33} [get_ports {dout[4]}]
set_property -dict {PACKAGE_PIN F19 IOSTANDARD LVCMOS33} [get_ports {dout[3]}]
set_property -dict {PACKAGE_PIN F20 IOSTANDARD LVCMOS33} [get_ports {dout[2]}]
set_property -dict {PACKAGE_PIN G19 IOSTANDARD LVCMOS33} [get_ports {dout[1]}]
set_property -dict {PACKAGE_PIN G20 IOSTANDARD LVCMOS33} [get_ports {dout[0]}]

set_property -dict {PACKAGE_PIN H20 IOSTANDARD LVCMOS33} [get_ports rst_o]
set_property -dict {PACKAGE_PIN K16 IOSTANDARD LVCMOS33} [get_ports miso]
set_property -dict {PACKAGE_PIN J16 IOSTANDARD LVCMOS33} [get_ports mosi]
set_property -dict {PACKAGE_PIN K19 IOSTANDARD LVCMOS33} [get_ports rdx]
set_property -dict {PACKAGE_PIN J19 IOSTANDARD LVCMOS33} [get_ports wrx]
set_property -dict {PACKAGE_PIN L16 IOSTANDARD LVCMOS33} [get_ports dcx]
set_property -dict {PACKAGE_PIN L17 IOSTANDARD LVCMOS33} [get_ports csx]
```

# 2)c代码
```c
#include <stdio.h>
#include "platform.h"
#include "xil_printf.h"
#include "xparameters.h"
#include "xil_io.h"
#include "sleep.h"

#define FMC16_BASE XPAR_MY_FMC16_IP_0_S00_AXI_BASEADDR

#define  RED        0xF800
#define  ORANGE     0xFC00
#define  YELLOW     0xFFE0
#define  GREEN      0x07E0
#define  CYAN       0x07FF
#define  BLUE       0x001F
#define  PURPPLE    0xF81F
#define  BLACK      0x0000
#define  WHITE      0xFFFF
#define  GRAY       0xD69A

const u16 colors[] = {
	RED,
	GREEN,
	BLUE,
	ORANGE,
	YELLOW,
	CYAN,
	PURPPLE,
	BLACK,
	WHITE,
	GRAY
};


void xfer_data(u16 data){
    Xil_Out32(FMC16_BASE+0x4, data);
    Xil_Out32(FMC16_BASE+0x0, 0x01);

    while(Xil_In32(FMC16_BASE+0xc)==0x0);
    Xil_Out32(FMC16_BASE+0xc, 0x00);
}

void xfer_cmd_pdata(u8 cmd, u16* pdata, u32 length){
    Xil_Out32(FMC16_BASE+0x8, length);
    xfer_data(cmd);

    while(length--){
    	xfer_data(*pdata++);
    }
}

void xfer_cmd_cdata(u8 cmd, u16 data, u32 length){
    Xil_Out32(FMC16_BASE+0x8, length);
    xfer_data(cmd);

    while(length--){
    	xfer_data(data);
    }
}

void xfer_cmd(u8 cmd){
	xfer_cmd_pdata(cmd,NULL,0);
}

void xfer_win(u16 xstart, u16 ystart, u16 width, u16 height)
{
    u16 cmd_list[2][5]={
    		{0x2a, xstart>>8, xstart&0xff, (xstart+width-1)>>8, (xstart+width-1)&0xff},
    		{0x2b, ystart>>8, ystart&0xff, (ystart+height-1)>>8, (ystart+height-1)&0xff},
    };

    xfer_cmd_pdata(cmd_list[0][0], (u16*)&(cmd_list[0][1]),4);
    xfer_cmd_pdata(cmd_list[1][0], (u16*)&(cmd_list[1][1]),4);
}

void xfer_color(u16 color, u16 width, u16 height){
	u32 length=width*height;
	xfer_cmd_cdata(0x2C, color, length);
}

int main()
{
    init_platform();

    print("Hello World\n\r");

    u16 cmd_list[][2]={
    		{0x11,0x00},
			{0x29,0x00},
    		{0x36,0x48},
			{0x3a,0x05}
    };

    xfer_cmd_pdata(cmd_list[0][0], NULL, 0);
    xfer_cmd_pdata(cmd_list[1][0], NULL, 0);
    usleep(120*1000);
    xfer_cmd_pdata(cmd_list[2][0], (u16*)&(cmd_list[2][1]), 1);
    xfer_cmd_pdata(cmd_list[3][0], (u16*)&(cmd_list[3][1]), 1);

    while(1){
		for(int i=0; i<sizeof(colors)/sizeof(*colors); i++){
			xfer_win(0,0,320,480);
			xfer_color(colors[i],320,480);
			sleep(1);
		}
    }

    cleanup_platform();
    return 0;
}
```

# 10)效果
<img width="251" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/db8b5d1b-9db1-46da-b85c-d6f20fa7b472">

# 11) mark_debug波形
<img width="758" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5048fa02-7ed9-4e30-a6f4-7ea2c6903610">
<img width="761" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d3babd88-9977-44b0-b35b-db7659a337b2">

从xfer_end到下一次xfer_start之间，需要63个cycles。还是非常慢的。它其实经历了多次读写过程：轮询读0xc，清零0xc，写数据0x4，写启动0x0。每次写寄存器都需要10几个cycles，这么多条指令执行，确实需要这么多cycles。
