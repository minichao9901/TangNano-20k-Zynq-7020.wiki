# delay
```c
#include "sleep.h"

sleep(1);  //等待1s
usleep(500000); // 等待500毫秒
```

# GPIO
```c
#include "xparameters.h"
#include "xgpio.h"

#define GPIO_DEVICE_ID XPAR_AXI_GPIO_0_DEVICE_ID // 根据实际硬件配置修改
#define LED_CHANNEL 1

// 初始化GPIO
Status = XGpio_Initialize(&gpio, GPIO_DEVICE_ID);

// 设置GPIO为输出
XGpio_SetDataDirection(&gpio, LED_CHANNEL, 0x00);

// 设置GPIO为输入
XGpio_SetDataDirection(&gpio, LED_CHANNEL, 0xff);

// 依次翻转四个GPIO引脚
XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0001);
XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0010);
XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b0100);
XGpio_DiscreteWrite(&gpio, LED_CHANNEL, 0b1000);
```