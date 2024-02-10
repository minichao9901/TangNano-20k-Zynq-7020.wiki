# 测试：配置模式
增加对HP0_DDR_LOWOCM的总线地址访问，并修改mb的cache地址范围为0x10000000--0x1fffffff。目标是寻找寻找为什么ocm_higher_addr不能访问？

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ec3b15c6-a895-45d7-9591-4948c770478d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/64fa719d-9501-4c5c-93b8-8067f084f939)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4111358b-ae63-4128-8738-bdc6ce42e9f3)


# 测试结果
mb+zynq，其中zynq程序为执行ocm_remap，mb执行打印和led点灯实验。  
结果，通过修改ld地址：
* 程序在ddr中运行，可以运行。打印ddr, ocm_lower_addr正常；打印ocm_hihger_addr输出为0。
* 程序在local memory中运行，可以运行。打印ddr, ocm_lower_addr正常；打印ocm_hihger_addr输出为0。
* 程序在ocm_higher_addr中运行，不能运行。
* 程序在ocm_lower_addr中运行，可以运行。打印ddr, ocm_lower_addr正常；打印ocm_hihger_addr输出为0。


![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b9ace764-c3dd-4527-94fa-e34c042913cf)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a0ff1d0c-b86e-47c0-a661-6d330c86c2e4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1c38c4eb-f933-43c8-88ca-733d9dd516fe)

结果分别是ddr/local_memory/ocm_lower_addr中运行的结果。在ocm_higher_addr中不能运行，因此没有结果

