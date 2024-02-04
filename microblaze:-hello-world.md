# 关于microblaze
* local memory范围8-128kB
* 一个hello world例程只消耗1.3k lut，还有25%的BRAM(64kB)

# hello_world例程
* 调出microblaze，只需要勾选上LMB Interface和AXI Data Interface就可以了
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1bb558af-5348-4c80-9624-bec782e9962b)
* 让它自动连线，它一条龙全搞定
* 注意要clock_wirzard要修改3点：1）输入时钟50MHz 2)输入时钟为单端 3）输入复位为低有效
* sdk的使用，与使用zynq没啥特别区别。用hello_world模板就可以hello world了。很容易。