# 改进点
* 使用了st77903的0x36指令，修改了RGB/BGR反。这样子避免了软件取反，耗费时间
* 使用库函数memcpy，大幅的优化了图像数据的copy速度（相比手动for循环），从20ms级别降低到3ms级别。
* 将rgb888to888与fill_pic函数合成一个fill_pic_new，这样减少一次图片的copy过程。时间从3ms减低到2ms级别。
* 如下是fill_pic_new的执行时间，大约2.6ms
* 效果：非常的丝滑，帧率接近于60Hz

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e80b83e4-d733-487b-96cf-f40d952fc89c)

# 代码
```c
#include <stdio.h>
#include "xil_printf.h"
#include "xparameters.h"
#include "xil_io.h"
#include "sleep.h"
#include "ff.h"
#include "xil_cache.h"
#include "xtime_l.h"
#include <string.h>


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

typedef struct{
	u8 txbuf[50];
	u8 rxbuf[50];
	u8 length;
}t_buf;

//#define BIST_MODE
t_buf WriteBuffer[]={
		{{0xf0, 0xc3}, {0x00},2},
		{{0xf0, 0x96}, {0x00},2},
		{{0xf0, 0xa5}, {0x00},2},
		{{0xe9, 0x20}, {0x00},2},
		{{0xe7,  0x80, 0x77, 0x1f, 0xcc}, {0x00}, 5},
		{{0xc1,  0x77, 0x07, 0xcf, 0x16}, {0x00},5},//Normal:VGHS/VGLS/VSP/VSN电压
		{{0xc2,  0x77, 0x07, 0xcf, 0x16}, {0x00},5},//Idle: VGHS/VGLS/VSP/VSN电压
		{{0xc3,  0x22, 0x02, 0x22, 0x04}, {0x00},5},//Normal: VGH/VGL/VSP/VSN Clk
		{{0xc4,  0x22, 0x02, 0x22, 0x04}, {0x00},5},//Idle: VGH/VGL/VSP/VSN Clk
		{{0xc5,  0xed},{0x00},2}, //VCOM
		{{0xe0, 0x87, 0x09, 0x0c, 0x06, 0x05, 0x03, 0x29, 0x32, 0x49, 0x0f, 0x1b, 0x17, 0x2a, 0x2f},{0x00},15},
		{{0xe1, 0x87, 0x09, 0x0c, 0x06, 0x05, 0x03, 0x29, 0x32, 0x49, 0x0f, 0x1b, 0x17, 0x2a, 0x2f},{0x00},15},
		{{0xe5, 0xbe, 0xf5, 0xb1, 0x22, 0x22, 0x25, 0x10, 0x22, 0x22, 0x22, 0x22, 0x22, 0x22, 0x22},{0x00},15},
		{{0xe6, 0xbe, 0xf5, 0xb1, 0x22, 0x22, 0x25, 0x10, 0x22, 0x22, 0x22, 0x22, 0x22, 0x22, 0x22},{0x00},15},
		{{0xec, 0x40, 0x03},{0x00},3},
		//{{0x36,  0x0c},{0x00},2},
		{{0x36,  0x04},{0x00},2},
		{{0x3a,  0x07},{0x00},2},
		{{0xb2,  0x00},{0x00},2},//GIP pattern
		{{0xb3,  0x01},{0x00},2},//video mode dot-inversion
		{{0xb4,  0x01},{0x00},2},
		{{0xb5,  0x00, 0x08, 0x00, 0x08},{0x00},5}, //vfp
		{{0xb6,  0xc7, 0x31},{0x00},3},
		{{0xa5,  0x00, 0x00, 0x00, 0x00, 0x00, 0x15, 0x2a, 0x8a, 0x02},{0x00},10},
		{{0xa6,  0x00, 0x00, 0x00, 0x00, 0x00, 0x15, 0x2a, 0x8a, 0x02},{0x00},10},
		{{0xba,  0x0a, 0x5a, 0x23, 0x10, 0x25, 0x02, 0x00},{0x00},8},
		{{0xbb,  0x00, 0x30, 0x00, 0x2c, 0x82, 0x87, 0x18, 0x00},{0x00},9},
		{{0xbc,  0x00, 0x30, 0x00, 0x2c, 0x82, 0x87, 0x18, 0x00},{0x00},9},
		{{0xbd, 0xa1, 0xb2, 0x2b, 0x1a, 0x56, 0x43, 0x34, 0x65, 0xff, 0xff, 0x0f},{0x00},12},
		{{0x35,  0x00},{0x00},2},
		{{0x21},{0x00},1},
		{{0x11},{0x00},1},
		{{0xff},{0x00},0},
		{{0x29},{0x00},1},
		{{0xff},{0x00},0},
		#ifdef BIST_MODE
		{{0xb0,  0xa5},{0x00},2},
		{{0xcc,  0x40, 0x00, 0x3f, 0x00, 0x14, 0x14, 0x20, 0x20, 0x03},{0x00},10},
		#endif
};

/*************************************************
 * reg rw functions
 ************************************************/
#define DMA_BASE_ADRR  0x40000000
#define DDR_BASE_ADDR  0x10000000

void wait_for_idle()
{
	u32 tmp;
	while(1){
		tmp=Xil_In32(DMA_BASE_ADRR+04);
		if(((tmp>>1)&0x1) == 1){
			break;
		}
	}
}

void dma_xfer(u32 mem_addr, u32 length)
{
    //Xil_DCacheFlush();  //加上这一句话，就可以运行！这里最关键！
	Xil_DCacheFlushRange(mem_addr, length);

	Xil_Out32(DMA_BASE_ADRR,  0x00010003);
	Xil_Out32(DMA_BASE_ADRR+0x30,  0x00010003);
	Xil_Out32(DMA_BASE_ADRR+0x18,  mem_addr);
	Xil_Out32(DMA_BASE_ADRR+0x28,  length);	 /*length is bytes*/
	wait_for_idle();
	//usleep(10);
}

void set_cfg(u32 mem_addr, u8 cmd, u8 addr, u8 mode, u16 length)
{
	u32 tmp=cmd;
	tmp|=addr<<8;
	tmp|=mode<<16;
	tmp|=length<<20;
	Xil_Out32(mem_addr,  tmp);
}

u32 get_cfg(u8 cmd, u8 addr, u8 mode, u16 length)
{
	u32 tmp=cmd;
	tmp|=addr<<8;
	tmp|=mode<<16;
	tmp|=length<<20;
	return tmp;
}

void set_npdata8(u32 mem_addr, u8 *pdata, u32 length){
	u32 addr=mem_addr;
	while(length--){
		Xil_Out8(addr++, *pdata++);
	}
}


/*************************************************
 * basic xfer functions
 ************************************************/
void xfer_cmd_pdata8(u32 mem_addr, u8 cmd, u8* pdata, u32 length){
	if(length==0)
		set_cfg(mem_addr, 0xde, cmd, 0b0101, length);  /*byte_mode=0, cs_mode=1, data_mode=0b01*/
	else
		set_cfg(mem_addr, 0xde, cmd, 0b0110, length); /*byte_mode=0, cs_mode=1, data_mode=0b10*/

	set_npdata8(mem_addr+4, pdata,length);
	dma_xfer(mem_addr, 4+length);
}


void xfer_cmd_pdata16_dma(u32 mem_addr, u32 length){
	//dma_xfer(mem_addr, 20*64);
	dma_xfer(mem_addr, length);
}


void seqs_init() {

	for (int i = 0; i < sizeof(WriteBuffer) / sizeof(*WriteBuffer); i++) {
		if (WriteBuffer[i].length == 0) {
			usleep(WriteBuffer[i].txbuf[0] * 1000);
			continue;
		}

		u8 cmd=WriteBuffer[i].txbuf[0];
		u8 *pdata=WriteBuffer[i].txbuf+1;
		u16 length=WriteBuffer[i].length-1;

		xfer_cmd_pdata8(DDR_BASE_ADDR, cmd, pdata, length);
		usleep(10); //this delay is need
		//xil_printf("Exec CMD=%x\r\n\r\n", cmd);
	}
}

/*************************************************
 * application functions
 ************************************************/
void load_sd_bmp(u8 *frame, const char *bmp_name);
void convertRGB888toRGB888(
		const uint8_t *input,
		uint8_t *output,
		int inputWidth, int inputHeight,
		int startX, int startY,
		int outputWidth, int outputHeight
		) ;


#define LCD_BPP             (24)

#define LCD_X_SIZE          (400U)                      /* available x pixel size */
#define LCD_Y_SIZE          (400U)		                /* available y pixle size */
#define LCD_PBYTE           ((LCD_BPP + 0) / 8)         /* bytes in pixel unit */
#define LCD_HBYTE           (LCD_X_SIZE * LCD_PBYTE)    /* bytes in horizontal line */

#define LCD_VSW             (1U)
#define LCD_HFP             (8U)
#define LCD_HBP             (8U)

#define LCD_TE_OFT          (25U)

#define NFRAMES   1
typedef u8 (*ArrayPtr)[400][20 * 64];
ArrayPtr ptr[NFRAMES];

u8 frame_src[1920*1080*3];
u8 frame_target[400*400*3];

void init_Arrayptr()
{
	for(int i=0; i<NFRAMES; i++){
		ptr[i]=(ArrayPtr)(0x11000000+400*20*64*i);
	}
}


void fill_pic(ArrayPtr ptr, u8 *pcolor) {
    u32 cmd1 = get_cfg(0xde, 0x60, 0b0011, 60);
    u32 cmd2 = get_cfg(0xde, 0x60, 0b0111, 60);

    // 遍历数组的每一行
    for (int i = 0; i < 400; ++i) {
        // 遍历每一行的每一个packet
        for (int j = 0; j < 20; ++j) {
            // 计算当前packet的起始地址
        	u8 *packet = (u8 *)(ptr + i) + j * 64; // ptr指向整个二维数组，ptr+i指向第i行，然后加上j个packet的偏移

            // 填充cmd部分
            u32 *cmd_ptr = (u32 *)packet;
            *cmd_ptr = (j == 19) ? cmd2 : cmd1; // 第20个packet使用cmd2，其余使用cmd1

            // 移动到color数据部分的起始地址
            packet += sizeof(cmd1);

            // 填充color数据部分
			memcpy(packet, pcolor, 60); /*库函数速度更快*/
			pcolor+=60;
//            for (int k = 0; k < 60; k += 3) {
//            	u8 r=*pcolor++;
//            	u8 g=*pcolor++;
//            	u8 b=*pcolor++;
//
//                packet[k] = r;
//                packet[k + 1] = g;
//                packet[k + 2] = b;
//            }
        }
    }
}

void fill_pic_new(
		const uint8_t *input, ArrayPtr ptr,
		int inputWidth, int inputHeight,
		int startX, int startY,
		int outputWidth, int outputHeight
)
{
    u32 cmd1 = get_cfg(0xde, 0x60, 0b0011, 60);
    u32 cmd2 = get_cfg(0xde, 0x60, 0b0111, 60);

    // 遍历数组的每一行
    for (int i = 0; i < outputHeight; ++i) {
        // 遍历每一行的每一个packet
        for (int j = 0; j < outputWidth*3/60; ++j) {
            // 计算当前packet的起始地址
        	u8 *packet = (u8 *)(ptr + i) + j * 64; // ptr指向整个二维数组，ptr+i指向第i行，然后加上j个packet的偏移

            // 填充cmd部分
            u32 *cmd_ptr = (u32 *)packet;
            *cmd_ptr = (j == 19) ? cmd2 : cmd1; // 第20个packet使用cmd2，其余使用cmd1

            // 移动到color数据部分的起始地址
            packet += sizeof(cmd1);

            // 填充color数据部分
            int inputIndex = ((startY + i) * inputWidth + startX + j*20) * 3;
			memcpy(packet,  &input[inputIndex], 60); /*库函数速度更快*/
        }
    }
}


void show_bmp();

XTime t1,t2,t3,t4;
void draw_bmp()
{
	int x=500,y=500;
	int dir_x=1, dir_y=1;

	XTime_GetTime(&t1);
	load_sd_bmp(frame_src, "shatan.bmp");	//1920x1080

	int i=0;
	while(1){
		if(dir_x) x+=1; else x-=1;
		if(dir_y) y+=1; else y-=1;

		if(x+400>1920) {x=1920-400; dir_x=0;} else if(x<0) {x=0; dir_x=1;}
		if(y+400>1080) {y=1080-400; dir_y=0;} else if(y<0) {y=0; dir_y=1;}

//		XTime_GetTime(&t2);
//		convertRGB888toRGB888(
//				frame_src,
//				(u8 *)frame_target,
//				1920,1080,
//				x,y,
//				400,400
//				);
//		XTime_GetTime(&t3);
//		fill_pic(ptr[i],(u8 *)frame_target);
		fill_pic_new(
				frame_src,
				ptr[i],
				1920,1080,
				x,y,
				400,400
				);
//		XTime_GetTime(&t4);
//
//		int dt32 = (u32)(t3-t2)*(1000000.0/COUNTS_PER_SECOND);
//		int dt43 = (u32)(t4-t3)*(1000000.0/COUNTS_PER_SECOND);
//		printf("ptr=%p, x=%d, y=%d, dt32=%d, dt43=%d\r\n", ptr[i], x,y,dt32,dt43);

		show_bmp();
	}
}

void show_bmp()
{
	u32 frame_index=0;
    do
    {
        /* vs(0x61) packet */
        for (int i = 0; i < LCD_VSW; i++)
        {
        	xfer_cmd_pdata8(DDR_BASE_ADDR, 0x61,NULL,0);
            usleep(40);
        }

        /* hbp(0x60) packet */
        for (int i = 0; i < LCD_HBP; i++)
        {
        	xfer_cmd_pdata8(DDR_BASE_ADDR, 0x60,NULL,0);
            usleep(40);
        }

        /* transmit display cache data to lcd line by line */
        for (int i = 0; i < LCD_Y_SIZE; i+=1)
        {
        	xfer_cmd_pdata16_dma((u32)ptr[frame_index][i],20*64);
            //usleep(35);
        }


        /* hfp(0x60) packet */
        for (int i = 0; i < LCD_HFP; i++)
        {
        	xfer_cmd_pdata8(DDR_BASE_ADDR, 0x60,NULL,0);
            usleep(40);
        }

//        frame_index++;
//        if(frame_index==NFRAMES){
//        	frame_index=0;
//        }

    }
    while(0);
}

int main()
{
/*
 *	在 void dma_xfer(u32 mem_addr, u32 length)中
 *  Xil_DCacheFlush();  //加上这一句话，就可以运行！这里最关键！
 *  其它地方都不需要加
 */

//   Xil_DCacheDisable();
	init_Arrayptr();
    seqs_init();
    draw_bmp();

    return 0;
}


//从SD卡中读取BMP图片
void load_sd_bmp(u8 *frame, const char *bmp_name)
{
	static 	FATFS fatfs;
	FIL 	fil;
	u8		bmp_head[54];
	UINT 	bmp_width,bmp_height,bmp_size;
	UINT 	br;

	f_mount(&fatfs,"",1);//挂载文件系统

	f_open(&fil, bmp_name,FA_READ);	//打开文件, 注意是bmp_24bits格式
	xil_printf("open bmp\n\r");
	f_lseek(&fil,0);//移动文件读写指针到文件开头

	f_read(&fil,bmp_head,54,&br);//读取BMP文件头

	//BMP图片的分辨率和大小
	bmp_width  = *(UINT *)(bmp_head + 0x12);
	bmp_height = *(UINT *)(bmp_head + 0x16);
	bmp_size   = *(UINT *)(bmp_head + 0x22);
	xil_printf("bmp information:\n\r");
	xil_printf(" width  = %d,\n\r height = %d,\n\r size   = %d bytes \n\r",
			bmp_width,bmp_height,bmp_size);

	//读出图片，写入DDR
	f_read(&fil, frame, bmp_width*bmp_height*3,&br);
	xil_printf("br=%d\r\n", br);

	for(int i=0; i<20; i++){
		xil_printf("%x\r\n", frame[i]);
	}

	//关闭文件
	f_close(&fil);

	Xil_DCacheFlush();     //刷新Cache，将数据更新至DDR3中
	xil_printf("display bmp\n\r");
}


void convertRGB888toRGB888(const uint8_t *input, uint8_t *output, int inputWidth, int inputHeight, int startX, int startY, int outputWidth, int outputHeight)
{
    int i, j;

    for (i = 0; i < outputHeight; i++) {
        int inputIndex = ((startY + i) * inputWidth + startX + 0) * 3;
        int outputIndex=(i * outputWidth + 0)*3;
    	memcpy(&output[outputIndex], &input[inputIndex],outputWidth*3); /*库函数速度更快*/

//        for (j = 0; j < outputWidth; j++) {
//            // Calculate the index in the RGB888 array
//            int inputIndex = ((startY + i) * inputWidth + startX + j) * 3;
//
//            // Extract RGB888 components
//            uint8_t b = input[inputIndex];
//            uint8_t g = input[inputIndex + 1];
//            uint8_t r = input[inputIndex + 2];
//
//            int outputIndex=(i * outputWidth + j)*3;
//            // Store in the output array
//            output[outputIndex] = r;
//            output[outputIndex+1] = g;
//            output[outputIndex+2] = b;
//        }
    }
}

```