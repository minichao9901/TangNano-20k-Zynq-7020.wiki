# 1) microblaze，开启Cache后，可以在AXI总线上挂一个Block RAM。是可以work的。
<img width="688" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d3578c45-0df5-4e38-add2-96a351f03675">
<img width="362" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8096882c-58cf-43b6-9342-da2a16083f52">

# 2) 去掉ILMB/DLMB，利用AXI blockram，也是可以工作的。不过需要注意：
## 1) Microblaze的M_AXI_IP要引出来，否则无法取指令
<img width="682" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/19d470dd-0868-4a93-953e-1a4532f1238a">

<img width="674" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/fd0f8f2d-9077-4440-8e0b-d1c0d82f3852">

## 2) AXI Blockram的Size要取的足够大，要能容纳下elf文件内容
<img width="776" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b0a6d969-ef21-4b59-a89d-60b12e41ae88">

## 3) 需要设置ld文件的Memory地址。如果嫌麻烦，可以删掉工程后，重新生成工程，这样它会自动寻找AXI总线上的RAM地址，并将其设置为ld文件memory的地址。
<img width="959" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2f70bd3b-00f3-4406-a809-3f7f27fc4feb">

## 4) 编译，运行，可以work。但是运行效果存在问题：1）printf不能工作；2)速度非常慢，本来LED灯应该按照500ms间隔进行闪烁，实际的效果感觉有3-4s的样子。