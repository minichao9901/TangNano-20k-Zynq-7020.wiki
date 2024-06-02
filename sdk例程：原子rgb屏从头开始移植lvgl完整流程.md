# 说明
* 基于原子zynq例程的《D:\FPGA\Atom\ZYNQ_SDK_7020\34_touch_draw_lcd》，该例程显示是rgb888
* 一般来说，调通了显示和触摸后，移植lvgl很容易
* 基于lvgl 8.2，从官网下载和裁剪。这个过程前面其它例程有，这里不再重复了。

# 程序关键点说明
* main.c中需要增加如下头文件
```c
#include "ACZ702_Lib/COMMON.h"
#include "lvgl/lvgl.h"
#include "lvgl/examples/porting/lv_port_disp_template.h"
#include "lvgl/examples/porting/lv_port_indev_template.h"
#include "lvgl/demos/lv_demos.h"
#include "xil_mmu.h"
```

* 不要使用Xil_DCacheDisable(), 否则刷频速度慢20倍，这通过lv_demo_benchmark()测试出来的。要使用mmu的配置，只将frame_buffer设置为NORM_NONCACHE
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a5c3ce49-d437-49ab-b5d9-9f22b9b578be)

* lv_conf.h文件
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a1cb2491-6f1f-4b07-8519-ec5cc3be8d7d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/817b54dc-113a-4c7d-90b2-6e743e1f81dc)

想跑哪些demo，把相应的宏打开

* lv_port_disp_template.c文件
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1de675fb-1412-4792-8568-8f08289a33d7)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/23b0c315-3ac3-402c-b74d-f823f9fba274)

```c
static void disp_flush(lv_disp_drv_t * disp_drv, const lv_area_t * area, lv_color_t * color_p)
{
    /*The most simple case (but also the slowest) to put all pixels to the screen one-by-one*/
	uint32_t frame_buffer_addr = (XPAR_PS7_DDR_0_S_AXI_BASEADDR + 0x6000000);
    uint8_t *p_frame=(uint8_t *)frame_buffer_addr;

    int32_t x;
    int32_t y;

    uint32_t stride=800*3;
    uint32_t curr_line_addr = area->y1 * stride ;
    for(y = area->y1; y <= area->y2; y++) {
        for(x = area->x1; x <= area->x2; x++) {
            /*Put a pixel to the display. For example:*/
            /*put_px(x, y, *color_p)*/
            p_frame[curr_line_addr + x*3 + 0] = color_p->ch.blue;
			p_frame[curr_line_addr + x*3 + 1] = color_p->ch.green;
			p_frame[curr_line_addr + x*3 + 2] = color_p->ch.red;
            color_p++;
        }
        curr_line_addr += stride;
    }

        xil_printf("x0=%d, x1=%d, y0=%d, y1=%d\r\n", area->x1,area->x2,area->y1,area->y2);

    /*IMPORTANT!!!
     *Inform the graphics library that you are ready with the flushing*/
    lv_disp_flush_ready(disp_drv);
}
```