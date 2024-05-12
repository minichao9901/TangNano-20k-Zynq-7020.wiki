# 用openocd+arm-none-eabi-gdb调试stm32
参考文献  
https://blog.csdn.net/zhengyangliu123/article/details/54934719/

## 首先创建my.cfg文件
```
source [find interface/stlink.cfg]
source [find target/stm32l4x.cfg]
#source [find target/stm32h7x.cfg]
```

## 其次执行openocd命令
注意，要确保这个时候板子插上电脑，并且stlink驱动正确安装了
```
openocd -f my.cfg
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dad7131d-bb52-467f-848e-3c65970cd846)

## 然后进入hello_world.elf文件的目录，执行arm-none-eabi-gdb命令
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6eb357b8-1f6f-4b4c-8c01-5a795ae91057)

```
arm-none-eabi-gdb hello_world.elf
```
```
target remote localhost: 3333
```

## 常见操作
```
monitor reset
monitor halt
load

info r
info stack
info variables

x/nfu addr
help x

x/32xw 0x20000000
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9e361804-ecdd-4f26-9cc4-3d1a2c6f929b)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c1b66589-c932-49c4-82c0-cc0df56b61ce)
