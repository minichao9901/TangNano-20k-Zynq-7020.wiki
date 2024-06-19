# 目标
* 第一步：创建axi4 full master与slave ip，用master读写slave
* 第二步，在axi4 full master/slave中，用二维数组替换
* 第三步，用bram替换

# 第一步
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f91ef16-9fc0-478f-a530-d93d9872b79f)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/82f684e5-4949-4db2-8e10-d3e7aeff54d4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6b1d45ca-55d8-4a30-891d-9b4423b973dd)
以上是axi4 master的设置，默认启动读写4k bytes

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/03b67f5d-5f3b-493a-8963-0e9274ba41b8)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b63801cd-2919-4f9e-8443-707824224459)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f5535ee-3a46-4b57-9896-f09bf949cf62)
以上是axi4 slave的修改，让其ram容量有4k bytes

# 仿真结果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f6eae58b-e2bc-41b1-a46c-534c74314788)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6bf478bd-accd-4722-9b4d-faa431f6ad18)
写入1-1024，读出也是1-1024正确

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/89c9759d-7cb6-4855-a399-ee6e0521c7e6)
观察axi4_slave的内部波形，可见4块reg_mem都写入了数据。