# 硬件设计
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9b1e1e5e-066b-492c-a425-7fa733fc23f7)

# ps_dma拷贝
```c
#define DMA_LENGTH	256	/* Length of the Dma Transfers */
int *Src=(int *)0x10000000;
int *Dst=(int *)0x44000000;


			XTime t1,t2;
			XTime_GetTime(&t1);
			Status = XDmaPs_Start(DmaInst, Channel, &DmaCmd, 0);
			if (Status != XST_SUCCESS) {
				return XST_FAILURE;
			}
			XTime_GetTime(&t2);
			int dt = (u32)(t2-t1) * (1000000.0/ COUNTS_PER_SECOND);
			xil_printf("dt=%dus\r\n", dt);
```

## 实验结果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/edba7f56-64a9-4c26-aeb2-76e81fa1cca5)
![0b11c767d5b54b86704411e714ac06b4](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7b9664ec-1c49-42d1-aa67-5688bfa05b81)
![37ca654609ee2b23b6bbc9bf2e5a0542](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7b51d582-9847-41d8-bb67-6abd564cadca)
 
用ILA的高级capture功能仔细测了一下，ps_dma访问bram还是有burst功能的。burst长度是4。每传输4个u32需要6个cycles。这样子传输256个u32需要384cycles，也就是3.84us。
它的AWPROTECT信号，有一个模式的切换过程。从Data sercure privileged切换到Data secure Unprivileged，这个估计是要花不少时间。

这样子，确实比axi_dma差不少。


# memcpy拷贝
```c
#define DMA_LENGTH	256	/* Length of the Dma Transfers */
int *Src=(int *)0x10000000;
int *Dst=(int *)0x44000000;


			XTime t1,t2;
			XTime_GetTime(&t1);
			Status = XDmaPs_Start(DmaInst, Channel, &DmaCmd, 0);
			if (Status != XST_SUCCESS) {
				return XST_FAILURE;
			}
			XTime_GetTime(&t2);
			int dt = (u32)(t2-t1) * (1000000.0/ COUNTS_PER_SECOND);
			xil_printf("dt=%dus\r\n", dt);
```

## 实验结果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6f2157a3-ada6-4838-ad13-dd5d4e34816a)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/86f4d84d-342e-449f-b51e-849a0c07e4d2)
