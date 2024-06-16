# 背景
* 由于库函数void AXI_SPI_Transfer(XSpi *SpiInstPtr, uint32_t Sel_Num, uint8_t *ReadBuffer, uint8_t *WriteBuffer, uint32_t BUFFER_SIZE)传输效率实在是太慢了，不能忍受。我们检查了库函数的执行过程，里面包含了大量的判断和轮训，还包括了read（对于驱动屏来说，完全不需要读），这些极大的浪费了时间，也没法发挥出fifo的效果。
* 于是，我们在之前用纯寄存器驱动qspi flash的基础上，做了适当改写，以驱动qspi lcd。效果非常好，大幅提高了帧率。
* 虽然帧率仍然只有14Hz左右，但是已经远远比之前好了。

# 对小梅哥AXI_SPI.c/h的改进
```c
/**
  *****************************************************************************
  * 						AXI_QUAD_SPI相关库
  *****************************************************************************
  *
  * @File   : AXI_SPI.c
  * @By     : Sun
  * @Version: V1.3
  * @Date   : 2021 / 11 / 04
  * @Shop	: https://xiaomeige.taobao.com/
  *
  *****************************************************************************
**/


#include "AXI_SPI.h"


XSpi AXI_SPI0;


#define QSPI_BASE 0x41E00000
void config_spi()
{
	Xil_Out32(QSPI_BASE+0x40, 0xa);        //soft_rst
	Xil_Out32(QSPI_BASE+0x28, 0x3fff);     //global_ie
	Xil_Out32(QSPI_BASE+0x1c, 0x80000000); //ie
}

void polling_tx_fifo_is_empty()
{
	u32 status=0;
	do{
		status=Xil_In32(QSPI_BASE+0x64);
	}
	while(!(status&0b100));
}

void start_spi_by_cs_mode(u32 cs_mode)
{
	if(cs_mode==0){/*normal*/
		Xil_Out32(QSPI_BASE+0x70, 0x00);  //选择0通道cs
		Xil_Out32(QSPI_BASE+0x60, 0x86);  //使能master，开始发数据
		polling_tx_fifo_is_empty();
		Xil_Out32(QSPI_BASE+0x70, 0x01);  //选择0通道cs的cs拉高
		Xil_Out32(QSPI_BASE+0x60, 0x186); //禁用master
	}
	else if(cs_mode==1){/*start_xfer set cs=0*/
		Xil_Out32(QSPI_BASE+0x70, 0x00);  //选择0通道cs
		Xil_Out32(QSPI_BASE+0x60, 0x86);  //使能master，开始发数据
		polling_tx_fifo_is_empty();
		Xil_Out32(QSPI_BASE+0x60, 0x186); //禁用master
	}
	else{/*stop_xfer set cs=1*/
		Xil_Out32(QSPI_BASE+0x60, 0x86);  //使能master，开始发数据
		polling_tx_fifo_is_empty();
		Xil_Out32(QSPI_BASE+0x70, 0x01);  //选择0通道cs的cs拉高
		Xil_Out32(QSPI_BASE+0x60, 0x186); //禁用master
	}
}


void polling_qspi_busy()
{
	u8 status;
	do{
		config_spi();

		Xil_Out32(QSPI_BASE+0x60, 0x1e6);
		Xil_Out32(QSPI_BASE+0x60, 0x186);
		Xil_Out32(QSPI_BASE+0x68, 0x05);
		Xil_Out32(QSPI_BASE+0x68, 0x00);

		start_spi_by_cs_mode(0);
		status=Xil_In32(QSPI_BASE+0x6c);  //first data drop
		status=Xil_In32(QSPI_BASE+0x6c);
	}
	while(status==0x03);
}

void pp_long(u8 cmd, u32 address, u8 *pdata, u32 length)
{
/* 这个程序表明，AXI QUAD SPI这个IP的CS是完全由软件管理的，可以非常灵活的拉高或者拉低
 * 这样可以实现，一个很长的Packet。这个是在API函数中没有实现的功能。必须用寄存器手搓。
 */
	Xil_Out32(QSPI_BASE+0x60, 0x1e6);
	Xil_Out32(QSPI_BASE+0x60, 0x186);

	Xil_Out32(QSPI_BASE+0x68, cmd);
	Xil_Out32(QSPI_BASE+0x68, (address>>16)&0xff);
	Xil_Out32(QSPI_BASE+0x68, (address>>8)&0xff);
	Xil_Out32(QSPI_BASE+0x68, address&0xff);

	u32 remain=length;
	if(remain<=250){
		for(int i=0; i<remain; i++){
			Xil_Out32(QSPI_BASE+0x68, *pdata++);
		}
		start_spi_by_cs_mode(0);
		return;
	}

	while(remain>=250){
		for(int i=0; i<250; i++){
			Xil_Out32(QSPI_BASE+0x68, *pdata++);
		}
		if(remain==250){
			start_spi_by_cs_mode(2);
		}
		else{
			start_spi_by_cs_mode(1);
		}
		remain-=250;
	}

	if(remain){
		for(int i=0; i<remain; i++){
			Xil_Out32(QSPI_BASE+0x68, *pdata++);
		}
		start_spi_by_cs_mode(2);
	}
}




/************************************************************************************************************
**  @brief	初始化PL_SPI设备
**  @param	SpiInstPtr		SPI对象
**  @param	SpiDeviceId		SPI设备ID
**  @param	SPI_Mode		SPI模式选择
** 	模式有以下几种：XSP_MASTER_OPTION				设置为主机（默认为从机）
** 					XSP_CLK_ACTIVE_LOW_OPTION		将时钟极性设为低电平有效（默认为高电平有效）
** 					XSP_CLK_PHASE_1_OPTION			片选信号后，第二个SCK边缘的数据有效（默认为第一个边缘有效）
** 					XSP_LOOPBACK_OPTION				设置为回环模式（默认为标准模式）
** 					XSP_MANUAL_SSELECT_OPTION		设置为手动片选模式（默认为自动片选模式）
**	Sample usage:	AXI_SPI_Init(&AXI_SPI0, SPI_DEVICE_ID, XSP_MASTER_OPTION);//初始化SPI设备，设为主机模式
************************************************************************************************************/
void AXI_SPI_Init(XSpi *SpiInstPtr, uint16_t SpiDeviceId,uint8_t SPI_Mode)
{
	XSpi_Config *ConfigPtr;

	//初始化SPI驱动程序
	ConfigPtr = XSpi_LookupConfig(SpiDeviceId);
	XSpi_CfgInitialize(SpiInstPtr, ConfigPtr,ConfigPtr->BaseAddress);

	//设置SPI的模式
	XSpi_SetOptions(SpiInstPtr, SPI_Mode);

	//启动SPI驱动程序
	XSpi_Start(SpiInstPtr);

	//禁用全局中断以使用轮询模式操作
	XSpi_IntrGlobalDisable(SpiInstPtr);

	config_spi();
}

/************************************************************************************************************
**	@brief	使用SPI进行主从之间的数据传输
**	@param	SpiInstPtr		SPI对象指针
**	@param	Sel_Num			从设备的编号，0~31（如果被设置为从设备，则此处无效）
**	@param	ReadBuffer		接受的数据所存储的数组
**	@param	WriteBuffer		发送的数据所存储的数组
**	@param	BUFFER_SIZE		接收与发送的数据的字节数
**	Sample usage:			//用SPI与0号从机通信，收发2字节
**							AXI_SPI_Transfer(&AXI_SPI0, 0, ReadBuffer, WriteBuffer, 2);
************************************************************************************************************/
void AXI_SPI_Transfer_1(XSpi *SpiInstPtr, uint32_t Sel_Num, uint8_t *ReadBuffer, uint8_t *WriteBuffer, uint32_t BUFFER_SIZE)
{
	//选择片选设备，一共32位，1在哪一位就选择哪一个为片选设备
	XSpi_SetSlaveSelect(SpiInstPtr, 1 << Sel_Num);

	//与从机进行数据传输，每发送一个字节就接受一个字节，发送的数据为WriteBuffer里的内容，接收的数据存在ReadBuffer里
	XSpi_Transfer(SpiInstPtr, WriteBuffer, ReadBuffer, BUFFER_SIZE);
}

void AXI_SPI_Transfer(XSpi *SpiInstPtr, uint32_t Sel_Num, uint8_t *ReadBuffer, uint8_t *WriteBuffer, uint32_t BUFFER_SIZE)
{
	//XSpi_SetSlaveSelect(SpiInstPtr, 1 << Sel_Num);
	pp_long(WriteBuffer[0], (u32)(WriteBuffer[1]<<16)+(u32)(WriteBuffer[2]<<8)+(u32)(WriteBuffer[3]), &WriteBuffer[4], BUFFER_SIZE-4);
}
```

# 效果
* 结果，帧率大幅度提高！流畅度大幅度提高，而且也不会卡死了。
* 目前：采用纯寄存器改写后，目前刷新一帧图像的时间是71ms，大约有14Hz左右。
* 为了进一步的改写，需要使用axi_stream提高qspi的效率。因为这个axi quadspi ip，它的每2次fifo传输之间的等待时间太长了。发送250 byte数据只要10us，但是等待需要70us，这个实在是不能忍。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/746476d1-e0d1-443f-86a9-5e081d8233b6)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/08b9f07d-b5b8-4551-8d42-3d6417689204)
