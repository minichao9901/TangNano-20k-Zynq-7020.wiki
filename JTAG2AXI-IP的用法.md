# JTAG2AXI IP的用法
# 1)目标
* 用jtag2axi这个ip代替vip，直接在上位机对模块进行读写寄存器操作
* 如果是操作寄存器的话，这个比axi traffice generator更方便。
* 往大的方向想，用这个ip可以实现jtag2any的目标

# 2)模块设计
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d571df2d-097b-495a-b31c-19e1be94895d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/06b5d162-59e9-4f9d-8f2a-61e3fcfd9995)

# 3)综合，烧入FPGA
# 4)打开sdk，在xsct界面输入以下
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0b5be766-9320-40c9-9b75-5bb0b50d19c8)

分别输入：connect, ta, ta 6, 选中jtag2axi

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/aae159ff-8353-46b0-95f2-87a09c1c92a4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c3b7bf25-b409-4156-aa35-49ce51b4ea2f)

用mwr写第1寄存器，往tx发数据。可以看到sscom收到发送的字符。  
从sscom点击发送，在用mrd读寄存器，可以看到收到数据。  

