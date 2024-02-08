# 存储器映射
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1738ca3e-dde9-497f-a012-2bec59032842)

# cache操作
```c
#include "xil_cache.h"

void Xil_DCacheEnable(void)
void Xil_DCacheDisable(void)
void Xil_DCacheInvalidate(void)
void Xil_DCacheInvalidateLine(u32 adr)
void Xil_DCacheInvalidateRange(INTPTR adr, u32 len)
void Xil_DCacheFlush(void)
void Xil_DCacheFlushLine(u32 adr)
void Xil_DCacheFlushRange(INTPTR adr, u32 len)

void Xil_ICacheEnable(void)
void Xil_ICacheDisable(void)
void Xil_ICacheInvalidate(void)
void Xil_ICacheInvalidateLine(u32 adr)
void Xil_ICacheInvalidateRange(INTPTR adr, u32 len)
```

# mmu操作(例如禁止某个地址区域的Cache，需要高级的操作)
```c
#include "xil_mmu.h"

void Xil_SetTlbAttributes(INTPTR Addr, u32 attrib);
void Xil_EnableMMU(void);
void Xil_DisableMMU(void);
void* Xil_MemMap(UINTPTR PhysAddr, size_t size, u32 flags);

例如：
//S=b1 TEX=b100 AP=b11, Domain=b1111, C=b0, B=b0
Xil_SetTlbAttributes(SHARE_BASE,0x14de2);    //禁用Cache缓存
```

# 全局异常与中断
```c
#include "xil_exception.h"

Xil_ExceptionEnable()
Xil_ExceptionDisable()
extern void Xil_ExceptionInit(void);
extern void Xil_ExceptionRegisterHandler(u32 Exception_id,
					 Xil_ExceptionHandler Handler,
					 void *Data);
```

# zynq访问ddr/ocm的方法 
```c
#include <stdio.h>
#include "xparameters.h"
#include "xgpio.h"
#include "sleep.h"
#include "xil_cache.h"
#include "xil_exception.h"
#include "xil_mmu.h"

#define GPIO_DEVICE_ID XPAR_AXI_GPIO_0_DEVICE_ID // 根据实际硬件配置修改
#define LED_CHANNEL 1
#define SHARE_BASE           0xffff0000                   //共享OCM首地址（其实是OCM3了）。这个地址非常重要，注意不是0xfffc0000，否则不能运行

void test_ddr(UINTPTR addr, u32 length, u8 mode)
{
    for(UINTPTR p=addr; p<addr+length; p+=4){
    	Xil_Out32(p,0x11223344);
    }

    for(UINTPTR p=addr; p<addr+length; p+=4){
    	int v= Xil_In32(p);
    	if(mode==0){
    		xil_printf("%p->%x\r\n",p,v);
    	}
    	else if(mode==1 && v!=11223344){
    		xil_printf("%p\r\n",p);
    	}
    }
}

int main() {
    XGpio gpio;
    int Status;

    Xil_DCacheDisable();

    //S=b1 TEX=b100 AP=b11, Domain=b1111, C=b0, B=b0
    Xil_SetTlbAttributes(SHARE_BASE,0x14de2);    //禁用Cache缓存

    xil_printf("Zynq GPIO test!\r\n");

    // 初始化GPIO
    Status = XGpio_Initialize(&gpio, GPIO_DEVICE_ID);
    if (Status != XST_SUCCESS) {
        printf("GPIO Initialization failed\n");
        return XST_FAILURE;
    }

    // 设置GPIO为输出
    XGpio_SetDataDirection(&gpio, LED_CHANNEL, 0x00);


    while (1) {
    	xil_printf("Zynq Print Now!\r\n");
        test_ddr(0x10000000,100,0); //test ddr
        test_ddr(SHARE_BASE,100,0); //test ocm
        //Xil_Out8(SHARE_BASE,33);

        // 依次翻转四个GPIO引脚
        XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0001);
        usleep(500000); // 等待500毫秒

        XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0010);
        usleep(500000);

        XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0100);
        usleep(500000);

        XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b1000);
        usleep(500000);
    }

    return 0;
}
```

