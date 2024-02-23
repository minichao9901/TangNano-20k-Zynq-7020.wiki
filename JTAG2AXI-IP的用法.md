# JTAG2AXI IP的用法
# 1)目标
* 用jtag2axi这个ip代替vip，直接在上位机对模块进行读写寄存器操作
* 如果是操作寄存器的话，这个比axi traffice generator更方便。
* 往大的方向想，用这个ip可以实现jtag2any的目标

# 2)模块设计
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d571df2d-097b-495a-b31c-19e1be94895d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/06b5d162-59e9-4f9d-8f2a-61e3fcfd9995)

# 3)综合，导出hardware+bitstream
# 4)打开sdk，烧录FPGA（没有cpu核也是可以烧录的，直接烧录）
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b38d8957-8be3-43ff-bc85-f046d4a6766e)

# 5)打开xsct界面，xsct界面输入以下启动jtag2axi
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0b5be766-9320-40c9-9b75-5bb0b50d19c8)

分别输入：connect, ta, ta 6, 选中jtag2axi

# 6)调试my_uart_ip模块
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/aae159ff-8353-46b0-95f2-87a09c1c92a4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c3b7bf25-b409-4156-aa35-49ce51b4ea2f)

用mwr写第1寄存器，往tx发数据。可以看到sscom收到发送的字符。  
从sscom点击发送，在用mrd读寄存器，可以看到收到数据。  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1fe128d9-ecc5-4013-90ba-d62e84ffdb54)

因为我们用了mark_debug，这是是抓到的my_uart_ip发送（通过jtag2axi写的），sscom接收的数据波形。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6569fa81-be7c-44f0-93f9-67fd1842e1c3)

这是是抓到的sscom发送，my_uart_ip接收的数据波形。

# 7)调试my_pwm_ip模块
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0c34dc20-a8f7-4c85-b196-9582610c6d75)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a1804464-6225-4f2d-913c-9cffc4a3b7c3)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/58152f49-439c-457e-9bc7-a995f90a7858)

我们用一条mwr指令，写入4个连续寄存器，一次性就可以把pwm打开。效果符合预期。