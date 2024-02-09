# 测试：配置模式
去掉local memory，看是否可以用ddr或者ocm运行程序？

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0ad6a28f-7057-43fb-888a-f2aba536a522)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/404c35d5-11da-4fbb-beeb-96f320151996)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/699062dc-4c0f-49a8-bca5-d9093bf97a5b)

# 测试结果
mb+zynq，其中zynq程序为执行ocm_remap，mb执行打印和led点灯实验。  
结果，通过修改ld地址：
* 程序在ddr中运行，不行。
* 程序在ocm_higher_addr中运行，不行。
* 程序在ocm_lower_addr中运行，不行。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8768575c-54d9-4e3c-8b10-7380e2322745)

# 看样子需要进一步分析解决方法