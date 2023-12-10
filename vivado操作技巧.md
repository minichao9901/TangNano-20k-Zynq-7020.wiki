## 1）如何给自己设计的ip自动生成例化模板？
https://blog.csdn.net/qq_34895681/article/details/129889977
* 首先，把要生成例化模板的HDL文件设置为top文件，并点击Open Elaborated Design
* 然后，在Tcl Console中执行指令
```tcl
xilinx::designutils::write_template -template -verilog
```
* 然后到这个路径下去取  
<img width="537" alt="image" src="https://github.com/minichao9901/fpga_verilog/assets/61445559/85119562-501f-456a-86d0-152c3fd3d071">

## 2) inout端口
* inout端口只能被定义为wire型，只能用assign赋值。
* 以下是典型用法  
```verilog
inout i2c_sda;
assign i2c_sda=(sda_en==1'b1)? i2c_sda_reg: 1'bz; //写

wire sda_in;
assign sda_in=i2c_sda; //读
```

## 3) verilog写模块收发/激励数据产生的标准套路：
* 定义2个核心计数器+状态机
* 输出可以用组合逻辑，条件就是前面的(2个计数器+状态机+输入)
* 输出也可以用时序逻辑。其实时序逻辑和组合逻辑差别就是延一拍，其它没啥差别。
* 从Mealy型状态机的角度去看，所有的输出，应该都是组合逻辑产生的。
* 模块与模块之间，用start_pulse, end_pulse来同步
* 可以看野火的i2c_eeprom章节。思路，让cnt_bit与数据位对齐非常好，可以简化数据收发的逻辑，例如：
```verilog
case(state)
SEND_D_ADDR: if(cnt_bit<=6)
                 i2c_sda_reg<=DEVICE_ADDR[6-cnt_bit];
             else
                 i2c_sda_reg<=0;
W_DATA:  i2c_sda_reg<=wr_data[7-cnt_bit];
```
