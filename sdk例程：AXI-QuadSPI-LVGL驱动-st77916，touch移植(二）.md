# 说明
* AXI IIC读不到ACK，经过深入研究，包括寄存器手搓，看起来是AXI IIC IP的问题。
* 用GPIO模拟IIC，可以正常触摸，但是读不到id
* 用PS_IIC，一切正常。因此PS_IIC对这个touch兼容性比较好。因此本文用的是PS_IIC

# i2c初始化及ic2_scan
```c
	PS_IIC_Init(&IIC0,XPAR_XIICPS_0_DEVICE_ID,100000);	//初始化设备IIC0，时钟频率为100kHz

	drv_rst();
	seqs_init();
	draw_eight_colors();

	tp_rst();
	i2c_scan();
	read_touch_id();
```

```c
void tp_rst()
{
	PS_GPIO_SetMode(TP_RST_PIN, OUTPUT, 1);
    PS_GPIO_SetPort(TP_RST_PIN,0);
	usleep(10*1000);
    PS_GPIO_SetPort(TP_RST_PIN,1);
	usleep(50*1000);
}

void i2c_scan()
{
	u8 data=0x01;
	for(int i=0; i<128; i++){
		//AXI_IIC_SeqRead_Reg(&AXI_IIC0,i,REG8, 0x01, &data, 1);
		PS_IIC_SeqRead_Reg(&IIC0,i,REG8, 0x01, &data, 1);
		//GT9147_RD_Reg(i<<1, 0x01, &data, 1);
		usleep(100);
	}
}

void drv_Touch_Write(u8 reg, u8 *buf, u8 length)
{
	//AXI_IIC_SeqWrite_Reg(&AXI_IIC0,0x15,REG8, reg, buf, length);
	PS_IIC_SeqWrite_Reg(&IIC0,0x15,REG8, reg, buf, length);
	//GT9147_WR_Reg(0x2A, reg, buf, length);
}

void drv_Touch_Read(u8 reg, u8 *buf, u8 length)
{
	//AXI_IIC_SeqRead_Reg(&AXI_IIC0,0x15,REG8, reg, buf, length);
	PS_IIC_SeqRead_Reg(&IIC0,0x15,REG8, reg, buf, length);
	//GT9147_RD_Reg(0x2A, reg, buf, length);
}

void read_touch_id()
{
	u8 data[4];
	drv_Touch_Read(0xA7, &data[0], 1);
	drv_Touch_Read(0xAA, &data[1], 1);
	drv_Touch_Read(0xA9, &data[2], 1);
	drv_Touch_Read(0xA6, &data[3], 1);
	printf("%x, %x, %x, %x\n", data[0], data[1], data[2], data[3]);
}
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/975930de-2e60-458a-aa9b-0151b898dbc0)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0ad94545-1f85-4882-8f5c-9098edeaf5a1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a44fcd60-aefe-4565-a0a9-449de0776c69)

1. 可见能正确扫描到地址  
2. 可见可以正确读取id

# 触摸
```c
void read_touch_point()
{
	u8 data[7];
	u8 finger_num=0;
	u16 xpos, ypos;

	drv_Touch_Read(0, &data[0], 7);
	// for(int i=0; i<7; i++){
	// 	printf("%x: %x\n", i, data[i]);
	// }

	finger_num=data[2]; //手指个数
	xpos=((u16)(data[3] &0x0F)<<8)+(u16)data[4];
	ypos=((u16)(data[5] &0x0F)<<8)+(u16)data[6];	

//	if(data[1]==0x00){
//		u8 touch_type=data[3]>>4;
//		if(touch_type==0x08){
//			printf("fnum=%d\n", finger_num);
//			printf("pressed: x=%d, y=%d\n", xpos, ypos);
//		}
//		else if(touch_type==0x04){
//			printf("fnum=%d\n", finger_num);
//			printf("released: x=%d, y=%d\n", xpos, ypos);
//		}
//	}

	if(finger_num){
		u8 touch_type=data[3]>>4;
		if(touch_type==0x08){
			printf("fnum=%d\n", finger_num);
			printf("pressed: x=%d, y=%d\n", xpos, ypos);
		}
		else if(touch_type==0x04){
			printf("fnum=%d\n", finger_num);
			printf("released: x=%d, y=%d\n", xpos, ypos);
		}
	}
}
```

```c
	while(1) {
		read_touch_point();
		usleep(20*1000);
	}
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/129e1087-5f11-4bdc-a935-0034acfcc554)

可以正确读到触摸点

# 
