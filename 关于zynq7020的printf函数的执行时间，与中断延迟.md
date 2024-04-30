# printf执行时间
![e97309027a0f392ed2785a30c0d883bf](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f5ebe2da-dc65-406d-a374-8742d52bbe18)

兄弟们，关于那个printf执行时间的问题，破案了。
确实是coresight_uart速度慢的原因。
printf("hello world\r\n")，用ps_uart只需要13us，用coresight_uart需要25ms。

# 中断延迟
![1e38ad225d9caa1765c7ed9514912b92](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e319906a-4eac-4563-8b05-fb56c59d746e)
![6d084d37a4ec570b24bce38e632e1791](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1493e2e4-a82f-42e9-8404-6f14964f2510)
gpio中断延时1us

![23f480530b268219d0be02cf15e8150b](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f3debd03-1924-42f4-84b0-88335f07f48a)
中断频率提高10kHz，就是这效果。开始断断续续了

![cb14b7b093b1cb843cd01f8c42b094ac](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c7db0b0e-ef1c-4b7d-a340-bd8fd5500549)
中间停了80ms，不知道是被什么优先级更高的中断抢占了？

![0ec982dbcbb0a6acd89fc0acfacefbf4](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b0f37a4d-af0f-48a5-a9ee-28dd39bef4fc)
中断频率降低到1kHz，就是这效果。也是有断断续续的，中间停了80ms。

![20e535e4e59d81bd1f701b13633c3701](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/87ecc6cf-4993-43ef-92b6-a7be34fcd4c1)
中断频率降低到100Hz，就是这效果。也是有断断续续的，中间停了80ms。
感觉不论频率多低，都是停一段时间。莫非这就是A9核的中断的非实时性？

# 程序代码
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
#include "ACZ702_Lib/COMMON.h"


#define PS_EMIO_KEY (54+0)
#define PS_EMIO_LED (54+1)


u8 state=0;
void PS_GPIO_IRQ_Handler(void *CallBackRef, uint32_t Bank, uint32_t Status)
{
    if(XGpioPs_IntrGetStatusPin(&GpioPs, PS_EMIO_KEY)) {
    	state=!state;
    	PS_GPIO_SetPort(PS_EMIO_LED,state);

    	XGpioPs_IntrClearPin(&GpioPs, PS_EMIO_KEY);
    }
}


int main_ps_emio(void)
{
    PS_GPIO_Init(); //初始化PS端MIO和EMIO
    //设置PL_LED(EMIO0)为输出并且初始为低电平
    PS_GPIO_SetMode(PS_EMIO_LED, OUTPUT, 0);

    return 0;
}

int main_gpio_irq(void)
{
	//GIC通用中断控制器初始化
	ScuGic_Init();

	{
		//初始化PS端GPIO
		PS_GPIO_Init();

		//设置PS_KEY(MIO47)方向为输入
		PS_GPIO_SetMode(PS_EMIO_KEY, INPUT, 0);
		//设置按键PS_KEY的中断为边沿敏感
		PS_GPIO_SetInt(PS_EMIO_KEY,XGPIOPS_IRQ_TYPE_EDGE_RISING);

		//初始化PS GPIO中断
		PS_GPIO_Int_Init(PS_GPIO_IRQ_Handler);
	}

	return 0;
}


static void SW0_intr_Handler()
{
	state=!state;
	PS_GPIO_SetPort(PS_EMIO_LED,state);

	printf("function1: SW0 Pressed.\r\n");
}

#define INTC_DEVICE_ID          XPAR_PS7_SCUGIC_0_DEVICE_ID
static XScuGic INTCInst;

int IntcInitFunction(u16 DeviceId)
{
    XScuGic_Config *IntcConfig;
    int status;

    // Interrupt controller initialisation
    IntcConfig = XScuGic_LookupConfig(DeviceId);
    status = XScuGic_CfgInitialize(&INTCInst, IntcConfig, IntcConfig->CpuBaseAddress);
    if(status != XST_SUCCESS) return XST_FAILURE;

    // Call to interrupt setup
    Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                                 (Xil_ExceptionHandler)XScuGic_InterruptHandler,
                                 &INTCInst);
    Xil_ExceptionEnable();
/*********************************(begin)****************************************/
    // Connect SW0 interrupt to handler
    status = XScuGic_Connect(&INTCInst,
    		XPS_FPGA0_INT_ID,
                             (Xil_ExceptionHandler)SW0_intr_Handler,
                             (void *)1);
    if(status != XST_SUCCESS) return XST_FAILURE;


    // Set interrupt type of SW0 to rising edge
    XScuGic_SetPriorityTriggerType(&INTCInst, XPS_FPGA0_INT_ID, 0x00, 0x03);

    // Enable SW0 interrupts in the controller
    XScuGic_Enable(&INTCInst, XPS_FPGA0_INT_ID);

/*********************************(end)****************************************/
    return XST_SUCCESS;
}


int main()
{
    init_platform();
//    XTime t1,t2;
//    XTime_GetTime(&t1);
//    printf("hello world!\r\n");
//    XTime_GetTime(&t2);
//
//    int dt21 = (u32)(t2-t1) * (1000000.0/ COUNTS_PER_SECOND);
//    xil_printf("dt21=%d\r\n", dt21);


    main_ps_emio();
    main_gpio_irq();
    //IntcInitFunction(INTC_DEVICE_ID);

    while(1){
//    	PS_GPIO_SetPort(PS_EMIO_LED, 0);
//    	sleep(1);
//    	PS_GPIO_SetPort(PS_EMIO_LED, 1);
//    	sleep(1);
    }

    cleanup_platform();
    return 0;
}

```