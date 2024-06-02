```c
//GPIO1，小梅哥扩展板
#define PS_KEY1 (54+4)
#define PS_KEY2 (54+5)
#define PS_KEY3 (54+6)
#define PS_KEY4 (54+7)
#define PS_KEY5 (54+8)

int main_ps_emio(void)
{
    PS_GPIO_Init(); //初始化PS端MIO和EMIO

    PS_GPIO_SetMode(PS_KEY1, INPUT, 1);
    PS_GPIO_SetMode(PS_KEY2, OUTPUT, 1);
    PS_GPIO_SetMode(PS_KEY3, INPUT, 1);
    PS_GPIO_SetMode(PS_KEY4, OUTPUT, 1);
    PS_GPIO_SetMode(PS_KEY5, INPUT, 1);
}

#define KEY1_PRES 	1  	//KEY1按下后返回值
#define KEY2_PRES	2	//KEY2按下后返回值
#define KEY3_PRES	3	//KEY3按下后返回值
#define KEY4_PRES   4	//KEY4按下后返回值
#define KEY5_PRES   5	//KEY5按下后返回值

u8 KEY_Scan(u8 mode)
{
	static u8 key_up = 1; // 按键松开标志
	if (mode == 1)
		key_up = 1; // 支持连按
	if (key_up && (KEY0 == 0 || KEY1 == 0 || KEY2 == 0 || WK_UP == 1))
	{
		usleep(10 * 1000);
		key_up = 0;
		if (PS_GPIO_SetPort(PL_KEY1) == 0)
			return KEY1_PRES;
		else if (PS_GPIO_SetPort(PL_KEY2) == 0)
			return KEY2_PRES;
		else if (PS_GPIO_SetPort(PL_KEY3) == 0)
			return KEY3_PRES;
		else if (PS_GPIO_SetPort(PL_KEY4) == 0)
			return KEY4_PRES;
		else if (PS_GPIO_SetPort(PL_KEY5) == 0)
			return KEY5_PRES;
	}
	else if (PS_GPIO_SetPort(PL_KEY1) == 1 && PS_GPIO_SetPort(PL_KEY2) == 1 && PS_GPIO_SetPort(PL_KEY3) == 1 && PS_GPIO_SetPort(PL_KEY4) == 1 && PS_GPIO_SetPort(PL_KEY5) == 1)
		key_up = 1;
	return 0; // 无按键按下
}
```