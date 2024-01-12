# 用EMIO来做UART的TX/RX脚
1. 配置上UART选EMIO，并使能EMIO
<img width="587" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6d1b900c-e15c-461b-bd33-e8be1a45f292">
<img width="648" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f18101c-2f0c-4fa8-aafb-35a4ab8d1d0c">

2. 注意UART使用的EMIO不是GPIO，它与GPIO是独立的。所以如果你没有使用GPIO的话，可以不用开启和配置GPIO。
<img width="250" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e1616887-8366-4e80-8e7e-706a6c6d1b32">

3. 引脚分配：我们用Z7 Nano的GPIO1的1和2脚作为UART的脚
```
set_property PACKAGE_PIN P14 [get_ports {GPIO_0_0_tri_io[0]}]
set_property PACKAGE_PIN R14 [get_ports {GPIO_0_0_tri_io[1]}]
set_property IOSTANDARD LVCMOS33 [get_ports {GPIO_0_0_tri_io[1]}]
set_property IOSTANDARD LVCMOS33 [get_ports {GPIO_0_0_tri_io[0]}]

set_property PACKAGE_PIN N17 [get_ports UART_0_0_rxd]
set_property PACKAGE_PIN P18 [get_ports UART_0_0_txd]
set_property IOSTANDARD LVCMOS33 [get_ports UART_0_0_rxd]
set_property IOSTANDARD LVCMOS33 [get_ports UART_0_0_txd]
```

# 按照流程，综合实现生成bitstream
# 打开sdk，用printf的模板，并修改如下
```c
#include <stdio.h>
#include "platform.h"
#include "xil_printf.h"
#include "sleep.h"

int main()
{
    //init_platform();   //这一句话注释，也是可以printf的。

    while(1){
    	print("Hello World\n\r");
    	usleep(10000);
    }

    cleanup_platform();
    return 0;
}
```

# 编译和运行。逻辑分析仪接Z7 Nano的GPIO1的1和2脚。结果正确！
<img width="960" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/135d24c1-144a-41f4-a523-69fe5a11d9ce">
