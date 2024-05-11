# 说明
板子用的是z7nano板子，ubuntu系统。确实是可以连上的。以前在windows环境下不能连上。

# cfg文件(my.cfg)
```
source [find interface/ftdi/digilent_jtag_hs3.cfg]
source [find target/zynq_7000.cfg]
#source [find target/stm32h7x.cfg]
```

说明，可以用locate命令找到这2个文件的路径：
```
locate -r "openocd.*zynq"
locate -r "openocd.*ftdi"
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/53fca182-c698-4b3e-8ffa-8770c969b7dd)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7725dcae-a040-4c47-8dde-03b178ff3806)


# 运行脚本(run)
```
openocd -f my.cfg
```
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d77db98a-f36d-40b9-935c-485b0ad4f6b8)

# 运行telnet调试
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9de8d47f-42da-4803-bf70-493df9281528)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d0f7ee3d-523a-4a28-b0b8-71401a659e3b)



# 运行程序自动生成的tcl脚本
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/bafe3afd-3f1b-42df-b849-6e44682691d4)

sdk每次烧录程序，都会自动在这个路径生成一个.tcl文件。可以查看其中的内容，用source的方法执行。