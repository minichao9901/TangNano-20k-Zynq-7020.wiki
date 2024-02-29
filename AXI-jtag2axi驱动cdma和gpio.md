# D1 框图
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/06f0569b-27d9-4408-b038-1bd5806da177)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/94691e47-5182-49fe-97ae-f226b57002dc)

gpio0用作sw输入，gpio1用作led输出

# D2 产生bitstream后，直接用sdk的xcst控制
产生bitstream后，可以copy到其它地方去保存。这样以后重新综合也不会冲掉结果。

# D3 控制led
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a7f2dc6f-d4f1-4af0-8357-b50058ef0c70)

注意GPIO的0x4寄存器是TRI寄存器，控制输入或者输出。默认是0xff，也就是输入。需要配置成0x00才能输出。
因此第1步是配置0x4为0x00输出，第2步是配置0x0寄存器来控制灯。

# D4 读取sw
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e8d891c6-65d9-4a13-b4f1-26319c61290c)
由于GPIO默认是输入，因此直接读取即可，不需要做任何配置。
可以看到，改变sw读到的值是不同的。

# D5 读写blockram
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/01d09c72-feba-481f-9460-20948fd5d132)

读写blockram正确。

# D6 测试key hole功能（固定地址）
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c0c7a3a8-b2d4-4d47-9f42-73328f110494)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/de909a78-5751-4217-951e-8c6bf3c622df)

