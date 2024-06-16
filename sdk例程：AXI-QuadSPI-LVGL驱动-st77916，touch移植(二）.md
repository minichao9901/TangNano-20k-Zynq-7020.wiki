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

# lv_port_indev_template.c/h
```c
/**
 * @file lv_port_indev_templ.c
 *
 */

 /*Copy this file as "lv_port_indev.c" and set this value to "1" to enable content*/
#if 1

/*********************
 *      INCLUDES
 *********************/
#include "lv_port_indev_template.h"
#include "../../lvgl.h"
#include "../../../ACZ702_Lib/COMMON.h"

/*********************
 *      DEFINES
 *********************/
#define TP_RST_PIN (54+3)
#define TP_INT_PIN (54+2)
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
		//AXI_IIC_SeqWrite_Reg(&AXI_IIC0,i,REG8, 0x01, &data, 1);
		//GT9147_RD_Reg(i<<1, 0x01, &data, 1);
        //AXI_IIC_SeqRead_Reg(&AXI_IIC0,i,REG8, 0x01, &data, 1);
        PS_IIC_SeqRead_Reg(&IIC0,i,REG8, 0x01, &data, 1);
		usleep(100);
	}
}

void drv_Touch_Write(u8 reg, u8 *buf, u8 length)
{
	//AXI_IIC_SeqWrite_Reg(&AXI_IIC0,0x15,REG8, reg, buf, length);
	//GT9147_WR_Reg(0x2A, reg, buf, length);
    PS_IIC_SeqWrite_Reg(&IIC0,0x15,REG8, reg, buf, length);
}

void drv_Touch_Read(u8 reg, u8 *buf, u8 length)
{
	//AXI_IIC_SeqRead_Reg(&AXI_IIC0,0x15,REG8, reg, buf, length);
	//GT9147_RD_Reg(0x2A, reg, buf, length);
    PS_IIC_SeqRead_Reg(&IIC0,0x15,REG8, reg, buf, length);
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


static u16 xpos, ypos;
bool read_touch_point(void)
{
	u8 data[7];
	u8 finger_num=0;

	drv_Touch_Read(0, &data[0], 7);

	finger_num=data[2]; //手指个数
	xpos=((u16)(data[3] &0x0F)<<8)+(u16)data[4];
	ypos=((u16)(data[5] &0x0F)<<8)+(u16)data[6];	

	if(finger_num==1){ //只支持单点触摸
		u8 touch_type=data[3]>>4;
		if(touch_type==0x08){
            return true;
		}
	}

    return false;
}

/**********************
 *      TYPEDEFS
 **********************/

/**********************
 *  STATIC PROTOTYPES
 **********************/

static void touchpad_init(void);
static void touchpad_read(lv_indev_drv_t * indev_drv, lv_indev_data_t * data);
static bool touchpad_is_pressed(void);
static void touchpad_get_xy(lv_coord_t * x, lv_coord_t * y);

/**********************
 *  STATIC VARIABLES
 **********************/
lv_indev_t * indev_touchpad;

/**********************
 *      MACROS
 **********************/

/**********************
 *   GLOBAL FUNCTIONS
 **********************/

void lv_port_indev_init(void)
{
    /**
     * Here you will find example implementation of input devices supported by LittelvGL:
     *  - Touchpad
     *  - Mouse (with cursor support)
     *  - Keypad (supports GUI usage only with key)
     *  - Encoder (supports GUI usage only with: left, right, push)
     *  - Button (external buttons to press points on the screen)
     *
     *  The `..._read()` function are only examples.
     *  You should shape them according to your hardware
     */

    static lv_indev_drv_t indev_drv;

    /*------------------
     * Touchpad
     * -----------------*/

    /*Initialize your touchpad if you have*/
    touchpad_init();

    /*Register a touchpad input device*/
    lv_indev_drv_init(&indev_drv);
    indev_drv.type = LV_INDEV_TYPE_POINTER;
    indev_drv.read_cb = touchpad_read;
    indev_touchpad = lv_indev_drv_register(&indev_drv);

}

/**********************
 *   STATIC FUNCTIONS
 **********************/

/*------------------
 * Touchpad
 * -----------------*/

/*Initialize your touchpad*/
static void touchpad_init(void)
{
    /*Your code comes here*/
    //AXI_IIC_Init(&AXI_IIC0,XPAR_IIC_0_DEVICE_ID);
    PS_IIC_Init(&IIC0,XPAR_XIICPS_0_DEVICE_ID,100000);	//初始化设备IIC0，时钟频率为100kHz
    tp_rst();
	// emio_init();
	// IIC_Init();
	read_touch_id();
}

/*Will be called by the library to read the touchpad*/
static void touchpad_read(lv_indev_drv_t * indev_drv, lv_indev_data_t * data)
{
    static lv_coord_t last_x = 0;
    static lv_coord_t last_y = 0;

    /*Save the pressed coordinates and the state*/
    if(touchpad_is_pressed()) {
        touchpad_get_xy(&last_x, &last_y);
        data->state = LV_INDEV_STATE_PR;
    } else {
        data->state = LV_INDEV_STATE_REL;
    }

    /*Set the last pressed coordinates*/
    //xil_printf("touch state=%d, x=%d, y=%d\r\n", data->state, last_x, last_y);
    data->point.x = last_x;
    data->point.y = last_y;
}

// static uint8_t key;
// extern uint8_t KEY_Scan(uint8_t mode);

/*Return true is the touchpad is pressed*/
static bool touchpad_is_pressed(void)
{
    /*Your code comes here*/
    return read_touch_point();
}

/*Get the x and y coordinates if the touchpad is pressed*/
static void touchpad_get_xy(lv_coord_t * x, lv_coord_t * y)
{
    /*Your code comes here*/
    *x=xpos; *y=ypos;
}


#else /*Enable this file at the top*/

/*This dummy typedef exists purely to silence -Wpedantic.*/
typedef int keep_pedantic_happy;
#endif

```

# 测试结果
* 触摸正常，但是容易卡死。从程序看，应该是卡死在axi_quadspi中了。可能还是帧率太低了。
* 进一步发现，无论是软件i2c，还是ps_i2c，都会卡死。是卡死在axi_quadspi了，卡死在仪表盘变化的时候，可能这个时候数据发送量太大了。axi_quadspi扛不住。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0eb90c96-0beb-473c-81c7-2c5910340d25)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/cd4c87f4-5c21-4e56-9192-8aab9d714594)
显示帧率只有3Hz

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/72b39e96-480b-44d0-a45d-e2c71415dd25)
axi_quadspi每发送256bytes只需要10us，但是却需要休息280us时间。实在是不能忍受啊。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2692d40a-ea73-4a5e-bb1c-81b1766ec1e7)

通过对XSpi_Transfer(SpiInstPtr, WriteBuffer, ReadBuffer, BUFFER_SIZE)函数里面的循环添加loop_cnt，并打印，结果如上。我们发现，里面有2个loop非常大，一个是用于
接收的，一个是用于发送的。对于我们驱动屏来说，接收是完全可以屏蔽掉的。于是，我们开始动手，对这个函数做了改造，注释到了receive部分，但我们发现，注释后qspi函数不能正常work了，各种try，折腾，都不能让它work。原因实在是未知。  
于是，我们放弃了这种线路，转向其它线路。  
我们尝试直接用寄存器重写XSpi_Transfer(SpiInstPtr, WriteBuffer, ReadBuffer, BUFFER_SIZE)函数。当然，是参考之前我们已经写过的，当时是用于驱动qspi flash，我们拿过来，稍微改造了一下就可以了。  
结果，帧率大幅度提高！流畅度大幅度提高，而且也不会卡死了。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/560867a9-e939-48ca-9697-6352993ef748)
目前：采用纯寄存器改写后，目前刷新一帧图像的时间是71ms，大约有14Hz左右。
