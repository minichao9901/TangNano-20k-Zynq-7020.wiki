# 寄存器操作函数(xil_io.h)
```c
u8 Xil_In8(UINTPTR Addr)
u16 Xil_In16(UINTPTR Addr)
u32 Xil_In32(UINTPTR Addr)
u64 Xil_In64(UINTPTR Addr)

void Xil_Out8(UINTPTR Addr, u8 Value)
void Xil_Out16(UINTPTR Addr, u16 Value)
void Xil_Out32(UINTPTR Addr, u32 Value)
void Xil_Out64(UINTPTR Addr, u64 Value)
```

# Cache操作函数
DDR访问，一般会关闭Dcache
```c
#include "xil_cache.h"

Xil_DCacheDisable();
Xil_DCacheDisable();
```

# GPIO
```c
#include <stdio.h>
#include "xparameters.h"
#include "xgpio.h"
#include "sleep.h"

#define GPIO_DEVICE_ID XPAR_AXI_GPIO_0_DEVICE_ID // 根据实际硬件配置修改
#define LED_CHANNEL 1

int main() {
    XGpio gpio;
    int Status;

    xil_printf("Microblaze GPIO test!\r\n");

    // 初始化GPIO
    Status = XGpio_Initialize(&gpio, GPIO_DEVICE_ID);
    if (Status != XST_SUCCESS) {
        printf("GPIO Initialization failed\n");
        return XST_FAILURE;
    }

    // 设置GPIO为输出
    XGpio_SetDataDirection(&gpio, LED_CHANNEL, 0x00);

    while (1) {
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

# Key_Interrupt
```c
#include "xparameters.h"
#include "xintc.h"
#include "xgpio.h"
#include "sleep.h"

#define KEY_DEV_ID       XPAR_AXI_GPIO_1_DEVICE_ID  //按键 AXI GPIO ID
#define LED_DEV_ID       XPAR_AXI_GPIO_0_DEVICE_ID  //LED AXI GPIO ID
#define INTC_DEVICE_ID   XPAR_INTC_0_DEVICE_ID      //中断控制器ID
#define EXCEPTION_ID     XIL_EXCEPTION_ID_INT       //中断异常ID
#define AXI_GPIO_INTR_ID XPAR_INTC_0_GPIO_1_VEC_ID  //AXI GPIO中断ID

static XIntc    Intc;                              //中断控制器实例
static XGpio    KEY_Gpio;                          //GPIO中断实例 按键
static XGpio    LED_Gpio;                          //GPIO实例

int led_value;          //LED值
int key_value;          //按键值
int Intr_times = 0;     //有效中断计数
int key_intr_flag = 0;  //中断标志

void GpioHandler(void *CallbackRef);

int main(){
    xil_printf("AXI GPIO INTERRUPT TEST!\r\n");
    //AXI_GPIO器件初始化
    XGpio_Initialize(&KEY_Gpio, KEY_DEV_ID);
    XGpio_Initialize(&LED_Gpio, LED_DEV_ID);
    //为指定的GPIO信道设置所有独立信号的输入/输出方向
    XGpio_SetDataDirection(&LED_Gpio, 1, 0);
    //设置LED初始值
    XGpio_DiscreteWrite(&LED_Gpio, 1, 0x0f);
//    sleep(2);
//    XGpio_DiscreteWrite(&LED_Gpio, 1, 0x00);


    XGpio_SetDataDirection(&KEY_Gpio, 1, 1);
//    while(1){
//    int v=XGpio_DiscreteRead(&KEY_Gpio, 1);
//    xil_printf("%d\r\n",v);
//    sleep(1);
//    }


    //初始化中断控制器
    XIntc_Initialize(&Intc, INTC_DEVICE_ID);
    //关联中断ID和中断服务函数
    XIntc_Connect(&Intc,AXI_GPIO_INTR_ID,(Xil_ExceptionHandler)GpioHandler,&KEY_Gpio );
    //使能中断
    XGpio_InterruptEnable(&KEY_Gpio, 1);
    //使能全局中断
    XGpio_InterruptGlobalEnable(&KEY_Gpio);
    //在中断控制器上启用中断向量
    XIntc_Enable(&Intc,AXI_GPIO_INTR_ID);
    //启动中断控制器
    XIntc_Start(&Intc, XIN_REAL_MODE);
    //设置并打开中断异常处理
    Xil_ExceptionInit();
    Xil_ExceptionRegisterHandler(EXCEPTION_ID,
            (Xil_ExceptionHandler)XIntc_InterruptHandler,&Intc);
    Xil_ExceptionEnable();

    while(1){
        if(key_intr_flag){        //检测中断标志信号有效
            key_value = XGpio_DiscreteRead(&KEY_Gpio, 1);  //读取按键值
            if(key_value != 3){             //检测按键是否按下
                if(Intr_times == 0)         //根据有效中断数点亮LED
                    led_value = 0x01;
                else if(Intr_times == 1)
                    led_value = 0x02;
                else if(Intr_times == 2)
                    led_value = 0x04;
                else
                    led_value = 0x08;
            //按键按下后点亮对应LED灯
            XGpio_DiscreteWrite(&LED_Gpio, 1, led_value);
            xil_printf("i = %d\r\n",Intr_times);  //打印当前的Intr_times
            Intr_times = (Intr_times + 1)%4;    //将计数值约束在0到3之间
            //延迟1秒
            sleep(1);
            }
        key_intr_flag = 0;              //中断标志清零
        }
    }
    return 0;
}

void GpioHandler(void *CallbackRef){
    XGpio *GpioPtr = (XGpio *)CallbackRef;
        key_intr_flag = 1;                   //接收到中断，标志信号拉高
        XGpio_InterruptDisable(GpioPtr, 1);  //关闭中断
        XGpio_InterruptClear(GpioPtr, 1);    //清除中断
        XGpio_InterruptEnable(GpioPtr, 1);   //使能中断
}
```

# Uartlite_Interrupt
```c
#include "xil_exception.h"
#include "xdebug.h"
#include "xparameters.h"
#include "xintc.h"
#include "xuartlite.h"
#include "xuartlite_l.h"

#define UART_DEVICE_ID XPAR_UARTLITE_0_DEVICE_ID     //串口器件ID
#define UART_INTR_ID   XPAR_INTC_0_UARTLITE_0_VEC_ID //串口中断ID
#define INTC_ID        XPAR_INTC_0_DEVICE_ID         //中断控制器ID

#define RX_NOEMPTY     XUL_SR_RX_FIFO_VALID_DATA     // 接收FIFO非空

static XIntc Intc;          //中断控制器实例
static XUartLite Uart;      //串口实例

void uart_handler(void *CallbackRef);

int main(void){
    //初始化串口设备
    XUartLite_Initialize(&Uart , UART_DEVICE_ID);

    xil_printf("hello!\r\n");
    //初始化中断控制器
    XIntc_Initialize(&Intc, INTC_ID);
    //关联处理函数
    XIntc_Connect(&Intc, UART_INTR_ID,(XInterruptHandler)uart_handler,&Uart);
    //使能串口
    XUartLite_EnableInterrupt(&Uart);
    //打开中断控制器
    XIntc_Start(&Intc, XIN_REAL_MODE);
    //使能中断控制器
    XIntc_Enable(&Intc,UART_INTR_ID);
    //设置并打开中断异常处理功能
    Xil_ExceptionInit();
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XIntc_InterruptHandler , &Intc);
        Xil_ExceptionEnable();
    while(1);
}

void uart_handler(void *CallbackRef)//中断处理函数
{
    u8 Read_data;
    u32 isr_status;
    XUartLite *InstancePtr= (XUartLite *)CallbackRef;

    //读取状态寄存器
    isr_status = XUartLite_ReadReg(InstancePtr->RegBaseAddress ,
                                   XUL_STATUS_REG_OFFSET);
    if(isr_status & RX_NOEMPTY){  //接收FIFO中有数据
        //读取数据
        Read_data=XUartLite_ReadReg(InstancePtr->RegBaseAddress ,
                                    XUL_RX_FIFO_OFFSET);
        //发送数据
        XUartLite_WriteReg(InstancePtr->RegBaseAddress ,
                           XUL_TX_FIFO_OFFSET, Read_data);
    }
}
```

# Uartlite_send_recv
```c
#include "xil_exception.h"
#include "xdebug.h"
#include "xparameters.h"
#include "xintc.h"
#include "xuartlite.h"
#include "xuartlite_l.h"
#include "sleep.h"

#define UART_DEVICE_ID XPAR_UARTLITE_0_DEVICE_ID     //串口器件ID
static XUartLite Uart;      //串口实例

int main(void) {
	//初始化串口设备
	XUartLite_Initialize(&Uart, UART_DEVICE_ID);

	//initial send
	char str[] =
			"hello world! i'm xujch! hello world! i'm xujch! hello world! i'm xujch!\r\n";
	char *p = &str[0];
	while (*p) {
		XUartLite_SendByte(Uart.RegBaseAddress, *p);
		p++;
	}

	//echo back
	while (1){
		char c=XUartLite_RecvByte(Uart.RegBaseAddress);
		XUartLite_SendByte(Uart.RegBaseAddress, c);
	}
}

```

以上程序，我们使用了XUartLite_RecvByte()和XUartLite_SendByte()这2个库函数，可以看看它是怎么写的：
```c
void XUartLite_SendByte(UINTPTR BaseAddress, u8 Data)
{
	while (XUartLite_IsTransmitFull(BaseAddress));

	XUartLite_WriteReg(BaseAddress, XUL_TX_FIFO_OFFSET, Data);
}

u8 XUartLite_RecvByte(UINTPTR BaseAddress)
{
	while (XUartLite_IsReceiveEmpty(BaseAddress));

	return (u8)XUartLite_ReadReg(BaseAddress, XUL_RX_FIFO_OFFSET);
}
```

# Timer_Interrupt
```c
#include <stdio.h>
#include "xparameters.h"
#include "xintc.h"
#include "xtmrctr.h"
#include "xil_exception.h"
#include "xgpio.h"
#include "xil_printf.h"

#define LED_DEV_ID          XPAR_GPIO_0_DEVICE_ID   //LED ID
#define INTC_ID             XPAR_INTC_0_DEVICE_ID   //中断控制器ID
#define TMRCTR_DEVICE_ID    XPAR_TMRCTR_0_DEVICE_ID //定时器中断ID

#define TMRCTR_INTR_ID  XPAR_INTC_0_TMRCTR_0_VEC_ID //定时中断ID

#define XIL_EXCEPTION_ID_INT    16U                 //中断异常ID

#define LED_Channel     1

XIntc Intc;     //中断控制器实例
XGpio led_gpio; //LED实例
XTmrCtr Timer;    //定时器实例

void timer_intr_hander(void *InstancePtr);

int main() {
	print("timer interrupt test\n");
	//初始化LED
	XGpio_Initialize(&led_gpio, LED_DEV_ID);
	//为指定的GPIO信道设置所有独立信号的输入/输出方向
	XGpio_SetDataDirection(&led_gpio, 1, 0);
	//设置LED初始值
	XGpio_DiscreteWrite(&led_gpio, 1, 0x0f);
	//定时器初始化
	XTmrCtr_Initialize(&Timer, TMRCTR_DEVICE_ID);
	//为指定的计时器启用指定的选项。
	XTmrCtr_SetOptions(&Timer, 0, XTC_INT_MODE_OPTION |    //中断操作
			XTC_AUTO_RELOAD_OPTION | //自动加载
			XTC_DOWN_COUNT_OPTION);  //递减计数

	//设置指定计时器的重置值
	XTmrCtr_SetResetValue(&Timer, 0, 50000000);
	//设置计时器回调函数，指定的计时器满一个周期时驱动程序将调用该回调函数
	XTmrCtr_SetHandler(&Timer, timer_intr_hander, &Timer);
	//开启定时器
	XTmrCtr_Start(&Timer, 0);
	//中断控制器初始化
	XIntc_Initialize(&Intc, INTC_ID);
	//关联中断源和中断处理函数
	XIntc_Connect(&Intc, TMRCTR_INTR_ID,
			(XInterruptHandler) XTmrCtr_InterruptHandler, &Timer);
	//开启中断控制器
	XIntc_Start(&Intc, XIN_REAL_MODE);
	//使能中断控制器
	XIntc_Enable(&Intc, TMRCTR_INTR_ID);
	//设置并打开中断异常处理
	Xil_ExceptionInit();
	Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
			(Xil_ExceptionHandler) XIntc_InterruptHandler, &Intc);
	Xil_ExceptionEnable();

	while (1)
		;
}

void timer_intr_hander(void *InstancePtr)  //回调函数
{
	static int led_state = 0x00;
	//检测计数是否满一个周期
	if (XTmrCtr_IsExpired(&Timer, 0)) {
		led_state = ~led_state;                       //LED状态翻转
		XGpio_DiscreteWrite(&led_gpio, 1, led_state); //输出LED值
	}
}
```

# Timer_PWM
```c
#include "xtmrctr.h"
#include "xparameters.h"
#include "xil_exception.h"
#include "xintc.h"
#include <stdio.h>
#include "sleep.h"


#define TMRCTR_DEVICE_ID        XPAR_TMRCTR_0_DEVICE_ID
#define TMRCTR_INTERRUPT_ID     XPAR_INTC_0_TMRCTR_0_VEC_ID

#define INTC_DEVICE_ID          XPAR_INTC_0_DEVICE_ID
#define INTC                    XIntc
#define INTC_HANDLER            XIntc_InterruptHandler

#define PWM_PERIOD              50000000    /* PWM period in (50 ms) */
#define TMRCTR_0                0            /* Timer 0 ID */
#define TMRCTR_1                1            /* Timer 1 ID */


int TmrCtrPwmExample_my(INTC *IntcInstancePtr, XTmrCtr *InstancePtr, u16 DeviceId,
								u16 IntrId);
INTC InterruptController;  /* The instance of the Interrupt Controller */
XTmrCtr TimerCounterInst;  /* The instance of the Timer Counter */


int main(void)
{
	int Status;

	/* Run the Timer Counter PWM example */
	Status = TmrCtrPwmExample_my(&InterruptController, &TimerCounterInst,
				  TMRCTR_DEVICE_ID, TMRCTR_INTERRUPT_ID);
}

int TmrCtrPwmExample_my(INTC *IntcInstancePtr, XTmrCtr *TmrCtrInstancePtr,
						u16 DeviceId, u16 IntrId)
{

	u8 DutyCycle;
	u32 Period;
	u32 HighTime;
	int Status;

	Status = XTmrCtr_Initialize(TmrCtrInstancePtr, DeviceId);
	Status = XTmrCtr_SelfTest(TmrCtrInstancePtr, TMRCTR_0);


	Period = PWM_PERIOD;
	HighTime = PWM_PERIOD;
	do {
		XTmrCtr_PwmDisable(TmrCtrInstancePtr);
		DutyCycle = XTmrCtr_PwmConfigure(TmrCtrInstancePtr, Period, HighTime); /*Config PWM*/
		XTmrCtr_PwmEnable(TmrCtrInstancePtr);
		xil_printf("PWM Configured for Duty Cycle = %d\r\n", DutyCycle);
		HighTime -= PWM_PERIOD / 20;
		sleep(1);
	} while (DutyCycle > 0);

	return Status;
}
```

# i2c读写eeprom（官方例程）
* 我们用了2个AXI IIC，分别读写z7nano上面的eeprom(at24c32)，和我的扩展板上的eeprom(at24c02)
* 使用的是官方的demo例程。需要说明的是，官方的demo例程是可以work的，但需要做一些修改，因为：at24c32的dev地址是0x50, mem地址是16bit, pagesize=32；at24c02的dev地址是0x51, mem地址是8bit，pagesize=8
* 因此，官方例程修改如下：
对于at24c32
```c
/************************** Constant Definitions *****************************/

/*
 * The following constants map to the XPAR parameters created in the
 * xparameters.h file. They are defined here such that a user can easily
 * change all the needed parameters in one place.
 */
#define IIC_DEVICE_ID			XPAR_IIC_1_DEVICE_ID
#define INTC_DEVICE_ID			XPAR_INTC_0_DEVICE_ID
#define IIC_INTR_ID			XPAR_INTC_0_IIC_1_VEC_ID

/*
 * The following constant defines the address of the IIC Slave device on the
 * IIC bus. Note that since the address is only 7 bits, this constant is the
 * address divided by 2.
 * The 7 bit IIC Slave address of the IIC EEPROM on the ML300/ML310/ML403/ML510/
 * ML501/ML505/ML507/ML510 boards is 0x50. The 7 bit IIC Slave address of the
 * IIC EEPROM on the ML605/SP601/SP605 boards is 0x54.
 * Please refer the User Guide's of the respective boards for further
 * information about the IIC slave address of IIC EEPROM's.
 */
#define EEPROM_ADDRESS		0x50	/* 0xA0 as an 8 bit number. */

/*
 * The page size determines how much data should be written at a time.
 * The ML310/ML300 board supports a page size of 32 and 16.
 * The write function should be called with this as a maximum byte count.
 */
#define PAGE_SIZE		16

/*
 * The Starting address in the IIC EEPROM on which this test is performed.
 */
#define EEPROM_TEST_START_ADDRESS   128

/**************************** Type Definitions *******************************/

/*
 * The AddressType for ML300/ML310/ML410/ML510 boards should be u16 as the
 * address pointer in the on board EEPROM is 2 bytes.
 * The AddressType for ML403/ML501/ML505/ML507/ML605/SP601/SP605 boards should
 * be u8 as the address pointer in the on board EEPROM is 1 bytes.
 */
typedef u16 AddressType;
```

对于at24c02，修改如下：
```c
/************************** Constant Definitions *****************************/

/*
 * The following constants map to the XPAR parameters created in the
 * xparameters.h file. They are defined here such that a user can easily
 * change all the needed parameters in one place.
 */
#define IIC_DEVICE_ID			XPAR_IIC_0_DEVICE_ID
#define INTC_DEVICE_ID			XPAR_INTC_0_DEVICE_ID
#define IIC_INTR_ID			XPAR_INTC_0_IIC_0_VEC_ID

/*
 * The following constant defines the address of the IIC Slave device on the
 * IIC bus. Note that since the address is only 7 bits, this constant is the
 * address divided by 2.
 * The 7 bit IIC Slave address of the IIC EEPROM on the ML300/ML310/ML403/ML510/
 * ML501/ML505/ML507/ML510 boards is 0x50. The 7 bit IIC Slave address of the
 * IIC EEPROM on the ML605/SP601/SP605 boards is 0x54.
 * Please refer the User Guide's of the respective boards for further
 * information about the IIC slave address of IIC EEPROM's.
 */
#define EEPROM_ADDRESS		0x51	/* 0xA0 as an 8 bit number. */

/*
 * The page size determines how much data should be written at a time.
 * The ML310/ML300 board supports a page size of 32 and 16.
 * The write function should be called with this as a maximum byte count.
 */
#define PAGE_SIZE		8

/*
 * The Starting address in the IIC EEPROM on which this test is performed.
 */
#define EEPROM_TEST_START_ADDRESS   128

/**************************** Type Definitions *******************************/

/*
 * The AddressType for ML300/ML310/ML410/ML510 boards should be u16 as the
 * address pointer in the on board EEPROM is 2 bytes.
 * The AddressType for ML403/ML501/ML505/ML507/ML605/SP601/SP605 boards should
 * be u8 as the address pointer in the on board EEPROM is 1 bytes.
 */
typedef u8 AddressType;
```
## 运行结果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/187cee00-e085-4fc9-b7fa-4fe2ff5bbdb2)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f7675688-4cc6-46a1-8f2e-fe16badb293f)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6d3f7336-f338-4350-86c3-6cc686d4e277)

# i2c读写eeprom（小梅哥例程，用的是zynq核，可以直接在microblaze核上运行。程序是完全兼容的。）
* 注意条件与前面的一样，需要注意AT24C02和AT24C32的设备地址，mem地址位宽，以及pagesize的差异
* AXI IIC这个IP本身不需要初始化，直接就可以使用。所以用在mb核上，直接可以进入读写
at24c02程序
```c
/**
  *****************************************************************************
  * 					使用AXI IIC IP核读写EEEPROM
  *****************************************************************************
  *
  * @File    : main.c
  * @By      : Sun
  * @Version : V1.1
  * @Date    : 2022 / 06 / 13
  *
  *****************************************************************************
**/
#include "COMMON.h"
#include "AXI_IIC.h"

#define SEND_PACK_SIZE 8 //AT24C02 EEPROM最多只能连续写一页数据(8byte)

int main(void)
{
	uint8_t Write_Data[SEND_PACK_SIZE];
	uint8_t Read_Data[SEND_PACK_SIZE];
	uint16_t i;
	uint16_t Error_Cnt=0;

	AXI_IIC_Init(&AXI_IIC0,XPAR_IIC_0_DEVICE_ID);	//初始化设备Iic，时钟频率为100kHz

	//将数据0~31放入数组Write_Data里
	for(i=0;i<SEND_PACK_SIZE;i++)
	{
		Write_Data[i]=i;
	}

	//将0~31写入EEPROM的第一页0~31地址里
	AXI_IIC_SeqWrite_Reg(&AXI_IIC0,0x51,REG8, 0x00,Write_Data,SEND_PACK_SIZE);

	usleep(100000);

	//读取EEPROM的第一页0~31地址里的数据，存放在Read_Data数组里
	AXI_IIC_SeqRead_Reg(&AXI_IIC0, 0x51,REG8, 0x00,Read_Data,SEND_PACK_SIZE);

	//对比Write_Data与Read_Data是否一致
	for(i=0;i<SEND_PACK_SIZE;i++)
	{
		if(Write_Data[i] != Read_Data[i])
		{
			Error_Cnt++;//记录错误数据个数
		}
	}

	printf("Error = %d !\n",Error_Cnt);//打印错误数据的个数，全对则为0，代表试验成功
	if(Error_Cnt == 0)
		printf("Write EEPROM successful !!!\n");
	else
		printf("Write EEPROM failed !!!\n");

	return 0;
}
```

at24c32程序
```c
/**
  *****************************************************************************
  * 					使用AXI IIC IP核读写EEEPROM
  *****************************************************************************
  *
  * @File    : main.c
  * @By      : Sun
  * @Version : V1.1
  * @Date    : 2022 / 06 / 13
  *
  *****************************************************************************
**/
#include "COMMON.h"
#include "AXI_IIC.h"

#define SEND_PACK_SIZE 32 //EEPROM最多只能连续写一页数据(32byte)

int main(void)
{
	uint8_t Write_Data[SEND_PACK_SIZE];
	uint8_t Read_Data[SEND_PACK_SIZE];
	uint16_t i;
	uint16_t Error_Cnt=0;

	AXI_IIC_Init(&AXI_IIC0,XPAR_IIC_1_DEVICE_ID);	//初始化设备Iic，时钟频率为100kHz

	//将数据0~31放入数组Write_Data里
	for(i=0;i<SEND_PACK_SIZE;i++)
	{
		Write_Data[i]=i;
	}

	//将0~31写入EEPROM的第一页0~31地址里
	AXI_IIC_SeqWrite_Reg(&AXI_IIC0,0x50,REG16, 0x00,Write_Data,SEND_PACK_SIZE);

	usleep(100000);

	//读取EEPROM的第一页0~31地址里的数据，存放在Read_Data数组里
	AXI_IIC_SeqRead_Reg(&AXI_IIC0, 0x50,REG16, 0x00,Read_Data,SEND_PACK_SIZE);

	//对比Write_Data与Read_Data是否一致
	for(i=0;i<SEND_PACK_SIZE;i++)
	{
		if(Write_Data[i] != Read_Data[i])
		{
			Error_Cnt++;//记录错误数据个数
		}
	}

	printf("Error = %d !\n",Error_Cnt);//打印错误数据的个数，全对则为0，代表试验成功
	if(Error_Cnt == 0)
		printf("Write EEPROM successful !!!\n");
	else
		printf("Write EEPROM failed !!!\n");

	return 0;
}
```

i2c读写操作函数（AXI_IIC.c/h）
```c
/**
  *****************************************************************************
  * 						AXI IIC应用库
  *****************************************************************************
  *
  * @File   : AXI_IIC.c
  * @By     : Sun
  * @Version: V1.4
  * @Date   : 2022 / 06 / 09
  * @Shop	: https://xiaomeige.taobao.com/
  *
  *****************************************************************************
**/


#include "AXI_IIC.h"

XIic AXI_IIC0;//例化IIC设备

/*********************************************************************
**  @brief	初始化AXI IIC设备
**  @param	InstPtr IIC设备实例化对象
**  Sample usage:	AXI_IIC_Init(&AXI_IIC0,XPAR_IIC_0_DEVICE_ID);//初始化AXI_IIC0
**  注：IIC频率在图形化界面的AXI IIC IP核中配置，默认为100K
***********************************************************************/
void AXI_IIC_Init(XIic *InstPtr, uint16_t DeviceId)
{
	XIic_Config *ConfigPtr;	//指向配置数据的指针
	//初始化IIC驱动程序
	ConfigPtr = XIic_LookupConfig(DeviceId);
	XIic_CfgInitialize(InstPtr, ConfigPtr,ConfigPtr->BaseAddress);
}

/************************************************************************************************************
**  @brief	写入一个字节数据到I2C设备指定寄存器地址
**  @param	InstPtr IIC设备实例化对象
**  @param	SlaveID	从机地址(7位地址)
**  @param	RegBIT	从机寄存器位数：REG8（8位）REG16（16位）
**  @param	reg		从机寄存器地址(8位或16位)
**  @param	Data	要写入的数据
**	Sample usage:	AXI_IIC_Write_Reg(&AXI_IIC0,0x12,REG8,0x34, 6);//写入数据6到0x34地址，从机地址0x12
************************************************************************************************************/
void AXI_IIC_Write_Reg(XIic *InstPtr,uint8_t SlaveID,uint8_t RegBIT, uint16_t reg, uint8_t dat)
{
	uint8_t Byte = 0;
	uint8_t WR_Buffer[3];
	if(RegBIT== REG16)
	{
		WR_Buffer[0] = reg>>8;
		WR_Buffer[1] = reg&0x00FF;
		WR_Buffer[2] = dat;
	}
	else if(RegBIT== REG8)
	{
		WR_Buffer[0] = reg;
		WR_Buffer[1] = dat;
	}


	//发送数据
	if(RegBIT== REG16)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 3,XIIC_STOP);
		}while(Byte < 3);
	}
	else if(RegBIT== REG8)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 2,XIIC_STOP);
		}while(Byte < 2);
	}
}
/************************************************************************************************************
**  @brief	读取I2C设备指定地址寄存器的数据
**  @param	InstPtr IIC设备实例化对象
**  @param	SlaveID	从机地址(7位地址)
**  @param	RegBIT	从机寄存器位数：REG8（8位）REG16（16位）
**  @param	reg		从机寄存器地址
**  @return			要读取的数据
**  Sample usage:	uint8_t value = AXI_IIC_Read_Reg(&AXI_IIC0,0x12,REG8,0x34);//从机设备地址为0x12，读取从机寄存器地址为0x34的数据
************************************************************************************************************/
uint8_t AXI_IIC_Read_Reg(XIic *InstPtr,uint8_t SlaveID,uint8_t RegBIT,uint16_t reg)
{
	uint8_t Byte = 0;
	uint8_t RD_Buffer[1],WR_Buffer[2];

	if(RegBIT== REG16)
	{
		WR_Buffer[0] = reg>>8;
		WR_Buffer[1] = reg&0x00FF;
	}
	else if(RegBIT== REG8)
	{
		WR_Buffer[0] = reg;
	}

	//发送数据
	if(RegBIT== REG16)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 2,XIIC_STOP);
		}while(Byte<2);
	}
	else if(RegBIT== REG8)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 1,XIIC_STOP);
		}while(Byte<1);
	}

	//接收数据
	do
	{
		Byte = XIic_Recv(InstPtr->BaseAddress, SlaveID,RD_Buffer, 1,XIIC_STOP);
	}while(Byte<1);

	return RD_Buffer[0];//返回读取到的值
}

/************************************************************************************************************
**  @brief	连续写入多个字节数据到I2C设备指定寄存器地址
**  @param	InstPtr IIC设备实例化对象
**  @param	SlaveID	从机地址(7位地址)
**  @param	RegBIT	从机寄存器位数：REG8（8位）REG16（16位）
**  @param	reg		从机寄存器地址(8位或16位)
**  @param	send_dat	要写入的数据
**  @param	send_len	写入数据的长度
**	Sample usage:	AXI_IIC_SeqWrite_Reg(&AXI_IIC0,0x12,REG8,0x34,send_dat,6);//将数组send_dat里的6个数据连续写入0x12设备的0x34到0x39寄存器
************************************************************************************************************/
void AXI_IIC_SeqWrite_Reg(XIic *InstPtr,uint8_t SlaveID,uint8_t RegBIT, uint16_t reg, uint8_t *send_dat, uint32_t send_len)
{
	uint32_t Byte = 0;
	uint8_t WR_Buffer[send_len+2];
	if(RegBIT == REG16)
	{
		WR_Buffer[0] = reg>>8;		//取高八位
		WR_Buffer[1] = reg&0x00FF;	//取低八位

		memcpy(WR_Buffer+2,send_dat,send_len);
	}
	else if(RegBIT == REG8)
	{
		WR_Buffer[0] = reg;

		memcpy(WR_Buffer+1,send_dat,send_len);
	}
	
	//发送数据
	if(RegBIT== REG16)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, send_len + 2,XIIC_STOP);
		}while(Byte < (send_len + 2));
	}
	else if(RegBIT== REG8)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, send_len + 1,XIIC_STOP);
		}while(Byte < (send_len + 1));
	}
}
/************************************************************************************************************
**  @brief	连续读取多个字节数据到I2C设备指定寄存器地址
**  @param	InstPtr IIC设备实例化对象
**  @param	SlaveID	从机地址(7位地址)
**  @param	RegBIT	从机寄存器位数：REG8（8位）REG16（16位）
**  @param	reg		从机寄存器地址(8位或16位)
**  @param	recv_data	将读取的数据存放在数组recv_data里
**  @param	recv_len	读取数据的长度
**	Sample usage:	AXI_IIC_SeqRead_Reg(&AXI_IIC0,0x12,REG8,0x34,recv_data,6);//将0x12设备的0x34到0x39寄存器里的数据读取到数组send_dat里，长度为6
************************************************************************************************************/
void AXI_IIC_SeqRead_Reg(XIic *InstPtr,uint8_t SlaveID, uint8_t RegBIT, uint16_t reg,uint8_t *recv_data, uint32_t recv_len)
{
	uint32_t Byte = 0;
	uint8_t WR_Buffer[2];

	if(RegBIT== REG16)
	{
		WR_Buffer[0] = reg>>8;
		WR_Buffer[1] = reg&0x00FF;
	}
	else if(RegBIT== REG8)
	{
		WR_Buffer[0] = reg;
	}

	//发送数据
	if(RegBIT== REG16)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 2,XIIC_STOP);
		}while(Byte<2);
	}
	else if(RegBIT== REG8)
	{
		do
		{
			Byte = XIic_Send(InstPtr->BaseAddress,SlaveID,WR_Buffer, 1,XIIC_STOP);
		}while(Byte<1);
	}

	//接收数据
	do
	{
		Byte = XIic_Recv(InstPtr->BaseAddress, SlaveID,recv_data, recv_len,XIIC_STOP);
	}while(Byte<recv_len);
}
```

## 补充说明
小梅哥的程序，编译后比较大，达到66kB，超过了我们给microblaze分配的64kB的空间。我们将ld文件中的部分section放到了ddr中。
* 看框图，microblaze的DP通过zynq的GP0接口可以访问到ddr/ocm。因此数据是可以访问到ddr的，但是指令不能访问到ddr。
* 实际的测试结果是：将.bss/.heap/.stack分配到ddr中可以运行，而如果将.text分配到ddr中则不能运行，因为.text需要取指令。进一步的测试表明，除了.text/.init/.fini外，其余的都可以放到ddr中，如下图所示。也就是说，只有.text/.init/.fini是跟取指令有关系的。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0719973d-a4e0-434e-94ca-1e808f1fb953)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/db4cd304-3a65-4bdb-ab83-fb144b17356e)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0587df83-154e-4f5b-8556-6b03d6e672be)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2d690212-27cf-43ca-8d6a-e8546b6ed17f)

