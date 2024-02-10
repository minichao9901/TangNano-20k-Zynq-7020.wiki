# 测试：配置模式
去掉mb的dp接口，将dc接口连接到axi_gpio和axi_uartlite，看dc接口是否可以访问外设？

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0ad6a28f-7057-43fb-888a-f2aba536a522)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4a84c57c-8945-44fe-85ad-570389959ae1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f597dd91-8523-43ea-bf14-ff07acd0db3c)

# 测试结果
mb+zynq，其中zynq程序为执行ocm_remap，mb执行打印和led点灯实验。  
结果，通过修改ld地址：
* 程序在ddr中运行，print/led不能工作，程序是否在运行无法判断。
* 程序在ocm_higher_addr中运行，print/led不能工作，程序是否在运行无法判断。
* 程序在ocm_lower_addr中运行，print/led不能工作，程序是否在运行无法判断。
* zynq可以打印ocm_remap的结果

# 看样子dc接口无法访问外设。通过进入调试模式发现，mb无法调试，可能mb没有运行。