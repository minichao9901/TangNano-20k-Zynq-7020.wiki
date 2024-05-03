# 说明
* 用定时器做按键滤波
* 具体用法是：配置好gpio中断和ttc中断。ttc先不开启。在gpio中断中开启定时器，定时10ms。当ttc中断达到后，关闭定时器，然后检测引脚状态，如果引脚状态为0表示按下，则进行事务处理。
* 效果非常好

# 程序
```c
u32 Key_Int_Num=0;

//按键中断处理函数，对应GPIO触发中断时给出标志值
void PS_GPIO_IRQ_Handler(void *CallBackRef, uint32_t Bank, uint32_t Status)
{
	int Int_State;

	Int_State = XGpioPs_IntrGetStatusPin(&GpioPs, KEY_S0);
	if(Int_State) {
		TTC_Tick_Start(&TTC0_1_Timer);//开启定时器，延时10ms
		Key_Int_Num |= 1;
	}

	Int_State = XGpioPs_IntrGetStatusPin(&GpioPs, KEY_S1);
	if(Int_State) {
		TTC_Tick_Start(&TTC0_1_Timer);//开启定时器，延时10ms
		Key_Int_Num |= 2;
	}

	Int_State = XGpioPs_IntrGetStatusPin(&GpioPs, KEY_S2);
	if(Int_State) {
		TTC_Tick_Start(&TTC0_1_Timer);//开启定时器，延时10ms
		Key_Int_Num |= 4;
	}
}

//TTC0定时器1的中断处理函数
void TTC0_1_IRQ_Handler(void *CallBackRef)
{
    uint32_t StatusEvent;
    /* ↓↓↓用户处理↓↓↓ */
    uint32_t Key_State;

    //关闭TTC0_1
    TTC_Tick_Stop(&TTC0_1_Timer);

    if(Key_Int_Num & 1){
    	Key_State = XGpioPs_ReadPin(&GpioPs, KEY_S0);
		if((!Key_State)){
			printf("key1 pressed!\r\n");
		    State=!State;
		    PS_GPIO_SetPort(PS_LED,State);
		}
    }

    if(Key_Int_Num & 2){
		Key_State = XGpioPs_ReadPin(&GpioPs, KEY_S1);
		if((!Key_State)){
			printf("key2 pressed!\r\n");
		    State=!State;
		    PS_GPIO_SetPort(PS_LED,State);
		}
    }

    if(Key_Int_Num & 4){
		Key_State = XGpioPs_ReadPin(&GpioPs, KEY_S2);
		if((!Key_State)){
			printf("key3 pressed!\r\n");
		    State=!State;
		    PS_GPIO_SetPort(PS_LED,State);
		}
    }


    /* ↑↑↑结束处理↑↑↑ */
    StatusEvent = XTtcPs_GetInterruptStatus(&TTC0_1_Timer);
    XTtcPs_ClearInterruptStatus(&TTC0_1_Timer, StatusEvent);
}


```

```c
/*
 * 使用PS_GPIO实现了按键控制LED功能:
 * PS端按键按下→PL端的灯亮起，松开熄灭
 * PL端按键按下→PS端的灯亮起，松开熄灭
*/
#include "ACZ702_Lib/COMMON.h"

u32 State=0;


int main_ttc_irq(void)
{
	ScuGic_Init();  //这个必须要最先初始化

    PS_GPIO_Init(); //初始化PS端MIO和EMIO
    PS_GPIO_SetMode(PS_LED, OUTPUT, 0);

	PS_GPIO_SetMode(KEY_S0, INPUT, 0);	//初始化GPIO54，设置为输入，通道选择按键
	PS_GPIO_SetMode(KEY_S1, INPUT, 0);	//初始化GPIO55，设置为输入，频率+按键
	PS_GPIO_SetMode(KEY_S2, INPUT, 0);	//初始化GPIO56，设置为输入，频率－按键
	PS_GPIO_SetMode(KEY_S3, INPUT, 0);	//初始化GPIO57，设置为输入，相位+按键
	PS_GPIO_SetMode(KEY_S4, INPUT, 0);	//初始化GPIO58，设置为输入，相位－按键

	PS_GPIO_Int_Init(PS_GPIO_IRQ_Handler);//初始化PS GPIO中断

	//设置引脚中断模式
	PS_GPIO_SetInt(KEY_S0, XGPIOPS_IRQ_TYPE_EDGE_FALLING);
	PS_GPIO_SetInt(KEY_S1, XGPIOPS_IRQ_TYPE_EDGE_FALLING);
	PS_GPIO_SetInt(KEY_S2, XGPIOPS_IRQ_TYPE_EDGE_FALLING);
	PS_GPIO_SetInt(KEY_S3, XGPIOPS_IRQ_TYPE_EDGE_FALLING);
	PS_GPIO_SetInt(KEY_S4, XGPIOPS_IRQ_TYPE_EDGE_FALLING);


	//设置TTC0_1为滴答定时器，用来做按键延时消抖，中断触发间隔为10ms，等待开启
	TTC_Tick_Init(&TTC0_1_Timer, XPAR_XTTCPS_1_DEVICE_ID, XPS_TTC0_1_INT_ID,
			10000, TTC0_1_IRQ_Handler);

	//TTC_Tick_Start(&TTC0_1_Timer);

	while(1)
	{

	}
	return 0;
}



int main(void)
{
	main_ttc_irq();
	return 0;
}

```