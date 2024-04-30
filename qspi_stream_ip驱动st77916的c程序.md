# 说明
* st77916是command mode
* 使用的仍然是st77903中用的qspi_ip，在byte排序上仍然是用的rgb88的排序（按byte序），其实不符合rgb565的需求（按half_word反序）。为了解决这个问题，我们在c程序中对1920x1080的原始图像做了rgb888->rgb565的处理，并对byte顺序做了调整，以适应这种情况（其实就是w16的msb/lsb byte交换）。程序中有说明。
* st77916的模组引脚如下：
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c8fd20d5-2b1f-4700-8539-1faf3f3c76f8)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3cf49634-3858-4db3-940c-09ee4108d861)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5da2321d-2a0a-4f17-903e-9a1094e3cd22)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/002f08de-6aaa-4350-bd33-83d3a2033928)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ed246427-aa0a-4251-ad58-7f3b3b3f85ff)

# bd说明
《axi4_stream_qspi3_st77916》 
 
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/343c99c6-6ef4-47a9-a109-e1c2717aaab1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/eafd9eae-5b07-4e41-ab0a-5286892b82e2)

# 刷单色图程序
```c
```

# 显示图片程序
```c
```

# 显示动画程序（等待te信号发图像数据，与te同步）
* 本来想利用te的中断，结果发现好像不行。开启te中断后，程序就卡死了，原因不清楚。于是我们用等待te信号高电平的方式来决定发数据，一样的实现了同步。
```c
```

# 效果
* 显示动画非常丝滑，但是图像中始终有一根亮线。刷单色图没有问题，因此可以排除玻璃的影响，可能是程序的问题。可能是程序遇到的边界问题？(后来找到原因了，0x13000000这个地址段ddr有坏道，换一个地址就可以了。）
```c
typedef u16 (*frame_target_type)[360*360];
frame_target_type frame_target=(frame_target_type)0x14000000;
```

* 逻辑分析仪抓到的波形可以看到，发送数据确实与te同步。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/653dc19a-5dda-45d5-a1e2-8a2a43eb3b4c)
```c
			xfer_win(0,0,360,360);
			for (int i = 0; i < LCD_Y_SIZE; i+=1)
			{
			   xfer_cmd_pdata16_dma((u32)ptr1[i],12*64);
			   usleep(30);
			}
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1b5aeddb-c3a3-4a83-b5ab-315ff39f645d)
```c
			xfer_win(0,0,360,360);
			for (int i = 0; i < LCD_Y_SIZE; i+=1)
			{
			   xfer_cmd_pdata16_dma((u32)ptr1[i],12*64);
			   //usleep(30);
			}
```


