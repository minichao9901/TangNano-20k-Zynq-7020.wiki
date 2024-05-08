* 1. 关于fifo，注意xip模式下固定为64, 位宽是32bit，因此容量是256bytes 
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/80c02b14-7d15-48a3-b85d-d218f09d2c20)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/28ed4ae1-1955-4b4d-a387-976b9c4c2ea0)

* 2. xip模式下的3个读命令0x0b/0xbb/0xeb
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/26f0c135-b4f5-414f-86b9-713ef6f426c2)

* 3. AXI-Full接口的Burst-type有3种
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1cc410ca-fe62-459e-8555-a3cce4dd2438)

* 4. Enhanced Mode的AXI-Full接口，DTR/DRR寄存器可以以32bits访问，支持Fixed Burst。适合CDMA读写。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3bd35efb-8316-4b15-9975-b3e440eda4cd)
