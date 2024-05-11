# step1: 核心思想，在总线上加一个ILA，通过ILA抓寄存器读写过程
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/666b72b6-bbbc-412d-85b1-ce944bf58ae9)


# step2: ILA捕捉，对于寄存器写，只需要保留这几个信号。注意Wready通常是一个脉冲宽度
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/217b5f62-bf1a-4aa0-9bdf-2b5201250289)

# step3：将ILA波形右键导出csv表格
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5c76def6-e796-418a-ad62-1c9178de27e3)

删除不必要的信号，只保留这几个。把名字改一下。按Wready=1做个筛选，由于Wready=1的宽度通常只有一个周期，因此非常适合做筛选。
写个excel表达式，直接转化为寄存器读写。