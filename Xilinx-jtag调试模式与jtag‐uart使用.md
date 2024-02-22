# 框图
启动jtag-uart的方法
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/91f71849-bedd-4fc1-bdaa-c7374fa650d7)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3a6419c4-6474-4ee3-b7cc-56ff1653077b)

# mb_bsp的设置
选择mdm作为stdin/stdout
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1df1269a-5b0d-4341-a66f-daceb2118de5)

# 程序
```c
#include <stdio.h>
#include "platform.h"
#include "xil_printf.h"
#include "xparameters.h"
#include "sleep.h"

int main()
{
    init_platform();

    while(1){
    	print("hello\r\n");
    	sleep(1);
    }

    cleanup_platform();
    return 0;
}
```

# 运行效果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/61191e03-1837-4ed6-86e2-19cb17e2deb7)

# 附录：xsct的一些命令
```
connect
ta     //list all targets
ta 2   //选择targets 2
help
help ta
jtagterminal -start
mrd 0x00000000 4
mwr 0x50 0x11223344
mrd 0x50
help mwr   //关于写的更多用法
help mrd   //关于读的更多用法
```
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7cac8463-b79f-417b-90bb-e4daca8c0515)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/62b27102-cd6e-4437-9fd5-cd5b2e5598bd)


![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/32e9fde5-774a-4236-8389-37aff3417d0d)

读取内存信息
