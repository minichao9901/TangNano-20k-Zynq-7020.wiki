# 无ILMB/DLMB的情形

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/04b4b9ba-8027-47b5-bd3d-19d51e8580bf)

# 有ILMB/DLMB的情形
* 使用IC/DC接口，兼容性最好的情形是指令通过IC->HP0接口，数据通过DP->GP0接口。也就是不使用DC。
* 不使用IC/DC接口，只使用IP/DP接口。这种情况，兼容性非常好。如果DP->GP0，兼容性非常好。如果DP->HP0，有些情况不能工作。
* IP/DP接口不仅可以运行程序，也可以访问外设。兼容性还比较好。但有一个问题，通过IP/DP在ddr中执行程序，由于没有cache，因此microblaze的sleep()函数延时很大，因为这个函数是用汇编命令实现的，本质是软件的行为。
* 通过DC接口不能读写外设