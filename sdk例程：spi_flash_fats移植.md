# D1 关键点
## 使用原子的W25Qxx读写框架
* 使用原子的W25Qxx读写框架，只需要实现底层的3个函数即可：W25QXX_Read, W25QXX_Write_Page, W25QXX_Erase_Sector
* 原子的W25Qxx读写框架，对上层FATFS提供的函数有2个：W25QXX_Read, W25QXX_Write。这2个函数可以提供任意长度的读写，里面已经包含了Sector_Erase的过程。
## FATFS移植
* FATFS的sector size注意不能小于512，不能超过4096。这个与W25QXX的Page不是一个概念。
* 对于W25Q128，由于其PageSize=256，刚开始的时候，我把FATFS的sector size也定义成256，折腾了2天，怎么也调不通。明明flash的读写函数已经调通了，但是FATFS就是不work。后来才发现这个问题。
* FATFS移植的注意点如下。sector_size安装512或者4096移植，都可以work。对于spi_flash推荐使用4096。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f4dcf46a-c830-4463-900c-faa83d937b71)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d82d03ad-8752-4e7a-ac95-7c598fceb1dc)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/319e54b7-ebef-416b-85b8-ab3068028e9f)

# D2 Sector_size=512移植的打印结果
```
hello
init
FlashID=0xEF 0x40 0x16
io_ctrl
read: 0
read: 63
Volume is not FAT formated; formating FAT
init
FlashID=0xEF 0x40 0x16
io_ctrl
io_ctrl
io_ctrl
write: 63
write: 64
write: 72
write: 76
write: 84
write: 92
write: 100
write: 0
io_ctrl
init
FlashID=0xEF 0x40 0x16
io_ctrl
read: 0
read: 63
Success to open SD card!
read: 76
0
write: 76
read: 64
0
15
write: 108
write: 64
read: 76
write: 76
io_ctrl
read: 108
15
www.openedv.com---www.openedv.com
src_str is equal to dest_str,SD card test success!
read: 64
read: 65
read: 66
read: 67
read: 68
read: 69
read: 70
read: 71
read: 72
read: 73
read: 74
read: 75
      4042 KiB total drive space.
      4041 KiB available.

```

# D3 Sector_size=4096移植的打印结果
```
hello
init
FlashID=0xEF 0x40 0x16
io_ctrl
read: 0
read: 63
Success to open SD card!
read: 65
write: 65
read: 64
write: 64
read: 65
0
read: 64
0
15
write: 69
write: 64
read: 65
write: 65
io_ctrl
read: 69
15
www.openedv.com---www.openedv.com
src_str is equal to dest_str,SD card test success!
read: 64
       477 KiB total drive space.
       477 KiB available.

```

2个的容量计算结果不一样。sector_size=4096速度会快很多，推荐使用sector_size=4096

# D3 附录
## FATFS版本
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/389bbc16-901f-4451-b570-cc39a48e0c7d)
下载v13可以了

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/acea7f67-f8ab-4e79-86b0-6bb821cdcb25)
程序只需要include一个ff.h就够了，非常简单

## 移植接口：diskio.c
```c

#include "diskio.h"
#include "ff.h"
#include "xil_types.h"

#include "sleep.h"
#include "xil_printf.h"
#include "..\ACZ702_Lib\COMMON.h"


#define SECTOR_SIZE		4096
#define BLOCK_SIZE		65536
#define NUM_SECTORS		1024

// #define SECTOR_SIZE		512
// #define BLOCK_SIZE		4096
// #define NUM_SECTORS		8192




/*-----------------------------------------------------------------------*/
/* Get Disk Status							*/
/*-----------------------------------------------------------------------*/

/*****************************************************************************/
/**
*
* Gets the status of the disk.
* In case of SD, it checks whether card is present or not.
*
* @param	pdrv - Drive number
*
* @return
*		0		Status ok
*		STA_NOINIT	Drive not initialized
*		STA_NODISK	No medium in the drive
*		STA_PROTECT	Write protected
*
* @note		In case Card detect signal is not connected,
*		this function will not be able to check if card is present.
*
******************************************************************************/
DSTATUS disk_status (
		BYTE pdrv	/* Drive number (0) */
)
{
		return RES_OK;
}

/*-----------------------------------------------------------------------*/
/* Initialize Disk Drive						 */
/*-----------------------------------------------------------------------*/
/*****************************************************************************/
/**
*
* Initializes the drive.
* In case of SD, it initializes the host controller and the card.
* This function also selects additional settings such as bus width,
* speed and block size.
*
* @param	pdrv - Drive number
*
* @return	s - which contains an OR of the following information
*		STA_NODISK	Disk is not present
*		STA_NOINIT	Drive not initialized
*		STA_PROTECT	Drive is write protected
*		0 or only STA_PROTECT both indicate successful initialization.
*
* @note
*
******************************************************************************/
DSTATUS disk_initialize (
		BYTE pdrv	/* Physical drive number (0) */
)
{
	xil_printf("init\n");
	AXI_SPI_Init(&AXI_SPI0, XPAR_SPI_0_DEVICE_ID, XSP_MASTER_OPTION|XSP_MANUAL_SSELECT_OPTION);
	FlashReadID();
	return RES_OK;
}


/*-----------------------------------------------------------------------*/
/* Read Sector(s)							 */
/*-----------------------------------------------------------------------*/
/*****************************************************************************/
/**
*
* Reads the drive
* In case of SD, it reads the SD card using ADMA2 in polled mode.
*
* @param	pdrv - Drive number
* @param	*buff - Pointer to the data buffer to store read data
* @param	sector - Start sector number
* @param	count - Sector count
*
* @return
*		RES_OK		Read successful
*		STA_NOINIT	Drive not initialized
*		RES_ERROR	Read not successful
*
* @note
*
******************************************************************************/
DRESULT disk_read (
		BYTE pdrv,	/* Physical drive number (0) */
		BYTE *buff,	/* Pointer to the data buffer to store read data */
		DWORD sector,	/* Start sector number (LBA) */
		UINT count	/* Sector count (1..128) */
)
{
    xil_printf("read: %d\n", sector);
	for(;count>0;count--)
	{
		W25QXX_Read(buff,sector*SECTOR_SIZE,SECTOR_SIZE);
		sector++;
		buff+=SECTOR_SIZE;
	}

	return RES_OK;
}

/*-----------------------------------------------------------------------*/
/* Miscellaneous Functions						*/
/*-----------------------------------------------------------------------*/

DRESULT disk_ioctl (
	BYTE pdrv,				/* Physical drive number (0) */
	BYTE cmd,				/* Control code */
	void *buff				/* Buffer to send/receive control data */
)
{

	DRESULT res = RES_OK;
    switch(cmd)
    {
	    case CTRL_SYNC:
			res = RES_OK;
	        break;
	    case GET_SECTOR_SIZE:
	        *(WORD*)buff = SECTOR_SIZE;
	        res = RES_OK;
	        break;
	    case GET_BLOCK_SIZE:
	        *(WORD*)buff = BLOCK_SIZE/SECTOR_SIZE;
	        res = RES_OK;
	        break;
	    case GET_SECTOR_COUNT:
	        *(DWORD*)buff = NUM_SECTORS;
	        res = RES_OK;
	        break;
	    default:
	        res = RES_PARERR;
	        break;
    }

	xil_printf("io_ctrl\n");
    return res;
}

/******************************************************************************/
/**
*
* This function is User Provided Timer Function for FatFs module
*
* @return	DWORD
*
* @note		None
*
****************************************************************************/

DWORD get_fattime (void)
{
	return	((DWORD)(2010U - 1980U) << 25U)	/* Fixed to Jan. 1, 2010 */
		| ((DWORD)1 << 21)
		| ((DWORD)1 << 16)
		| ((DWORD)0 << 11)
		| ((DWORD)0 << 5)
		| ((DWORD)0 >> 1);
}

/*****************************************************************************/
/**
*
* Reads the drive
* In case of SD, it reads the SD card using ADMA2 in polled mode.
*
* @param	pdrv - Drive number
* @param	*buff - Pointer to the data to be written
* @param	sector - Sector address
* @param	count - Sector count
*
* @return
*		RES_OK		Read successful
*		STA_NOINIT	Drive not initialized
*		RES_ERROR	Read not successful
*
* @note
*
******************************************************************************/
DRESULT disk_write (
	BYTE pdrv,			/* Physical drive nmuber (0..) */
	const BYTE *buff,	/* Data to be written */
	DWORD sector,		/* Sector address (LBA) */
	UINT count			/* Number of sectors to write (1..128) */
)
{
	xil_printf("write: %d\n", sector);
	for(;count>0;count--)
	{
		W25QXX_Write((u8*)buff,sector*SECTOR_SIZE,SECTOR_SIZE);
		buff+=SECTOR_SIZE;
		sector++;
	}

	return RES_OK;
}

```

# ffconf.h
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/513eed66-11be-4a7a-aff9-dff72876169e)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0cd53f0a-beca-4832-890e-47fbcaeddb62)

普通的使用，设置以上2点即可

## main.c
```c

#include "ACZ702_Lib/COMMON.h"
#include "xil_cache.h"
#include "FATFS/ff.h"

qspi_buff_t qspi_buffer;

#include "xparameters.h"
#include "xil_printf.h"
#include "xdevcfg.h"

#define FILE_NAME "ZDYZ.txt"                //定义文件名

const char src_str[30] = "www.openedv.com"; //定义文本内容
char dest_str[30] = "";
static FATFS fs;                         //文件系统
BYTE work[FF_MAX_SS];

//初始化文件系统
int platform_init_fs()
{
	FRESULT status;
	TCHAR *Path = "0:";

    //注册一个工作区(挂载分区文件系统)
    //在使用任何其它文件函数之前，必须使用f_mount函数为每个使用卷注册一个工作区
	status = f_mount(&fs, Path, 1);  //挂载SD卡
	if (status != FR_OK) {
		xil_printf("Volume is not FAT formated; formating FAT\r\n");
		//格式化SD卡
		status = f_mkfs(Path, FM_ANY, 0, work, sizeof work);
		if (status != FR_OK) {
			xil_printf("Unable to format fs\r\n");
			return -1;
		}
		//格式化之后，重新挂载SD卡
		status = f_mount(&fs, Path, 1);
		if (status != FR_OK) {
			xil_printf("Unable to mount fs\r\n");
			return -1;
		}
	}
	return 0;
}

//挂载SD(TF)卡
int sd_mount()
{
    FRESULT status;
    //初始化文件系统（挂载SD卡，如果挂载不成功，则格式化SD卡）
    status = platform_init_fs();
    if(status){
        xil_printf("ERROR: f_mount returned %d!\n",status);
        return XST_FAILURE;
    }
    return XST_SUCCESS;
}

//SD卡写数据
int sd_write_data(char *file_name,u32 src_addr,u32 byte_len)
{
    FIL fil;         //文件对象
    UINT bw;         //f_write函数返回已写入的字节数
    FRESULT status;

    //打开一个文件,如果不存在，则创建一个文件
    status=f_open(&fil,file_name,FA_CREATE_ALWAYS | FA_WRITE);
    xil_printf("%d\n", status);
    //移动打开的文件对象的文件读/写指针     0:指向文件开头
    f_lseek(&fil, 0);
    //向文件中写入数据
    status==f_write(&fil,(void*) src_addr,byte_len,&bw);
    xil_printf("%d\n", status);
    xil_printf("%d\r\n", bw);
    //关闭文件
    f_close(&fil);
    return 0;
}

//SD卡读数据
int sd_read_data(char *file_name,u32 src_addr,u32 byte_len)
{
	FIL fil;         //文件对象
    UINT br;         //f_read函数返回已读出的字节数

    //打开一个只读的文件
    f_open(&fil,file_name,FA_READ);
    //移动打开的文件对象的文件读/写指针     0:指向文件开头
    f_lseek(&fil,0);
    //从SD卡中读出数据
    f_read(&fil,(void*)src_addr,byte_len,&br);
    xil_printf("%d\r\n", br);
    //关闭文件
    f_close(&fil);
    return 0;
}

//main函数
int main_fats()
{
    int status,len;

    status = sd_mount();           //挂载SD卡
    if(status != XST_SUCCESS){
		xil_printf("Failed to open SD card!\n");
		return 0;
    }
    else
        xil_printf("Success to open SD card!\n");

    len = strlen(src_str);         //计算字符串长度
    //SD卡写数据
    sd_write_data(FILE_NAME,(u32)src_str,len);
    //SD卡读数据
    sd_read_data(FILE_NAME,(u32)dest_str,len);

    xil_printf("%s---%s\n", src_str, dest_str);

    //比较写入的字符串和读出的字符串是否相等
    if (strcmp(src_str, dest_str) == 0)
    	xil_printf("src_str is equal to dest_str,SD card test success!\n");
    else
    	xil_printf("src_str is not equal to dest_str,SD card test failed!\n");



    DWORD fre_clust, fre_sect, tot_sect;

    /* Get volume information and free clusters of drive 1 */
    FATFS *pfs=&fs;
    f_getfree("0:", &fre_clust, &pfs);

    /* Get total sectors and free sectors */
    tot_sect = (fs.n_fatent - 2) * fs.csize;
    fre_sect = fre_clust * fs.csize;

    /* Print the free space (assuming 512 bytes/sector) */
    printf("%10lu KiB total drive space.\n%10lu KiB available.\n", tot_sect / 2, fre_sect / 2);

    return 0;
  }


int main_qspi_write_read_test(void)
{
	/*这里XSP_MANUAL_SSELECT_OPTION非常重要，对于spi普通模式，XSP_MANUAL_SSELECT_OPTION勾选表示自动管理NSS*/
	/*如果不勾选，那么一次只能发送不超过FIFO Size的数量，这是没法用的*/
	AXI_SPI_Init(&AXI_SPI0, XPAR_SPI_0_DEVICE_ID, XSP_MASTER_OPTION|XSP_MANUAL_SSELECT_OPTION);
	FlashReadID();
	qspi_buffer.wr_length=4096;
	qspi_buffer.rd_length=4096;

	qspi_buffer.wr_en=1;
	qspi_buffer.rd_en=1;
	qspi_buffer.flash_start_addr=69*4096;

	for(int i=0; i<4096; i++){
		qspi_buffer.wr_buff[i]=i*i;
		qspi_buffer.rd_buff[i]=0;
	}

	//W25QXX_Write(qspi_buffer.wr_buff, qspi_buffer.flash_start_addr, qspi_buffer.wr_length);
	W25QXX_Read(qspi_buffer.rd_buff, qspi_buffer.flash_start_addr, qspi_buffer.rd_length);

	for (int Count = 0; Count < qspi_buffer.rd_length; Count++) {
		printf("%d: %x--%x\n", Count, qspi_buffer.wr_buff[Count], qspi_buffer.rd_buff[Count]);
	}

	return 0;
}


int main(void)
{
	//Xil_DCacheDisable();
	xil_printf("hello\r\n");
	main_fats();

	//main_qspi_write_read_test();
}

```

# qspi.c/h
```c
```

```c
```


