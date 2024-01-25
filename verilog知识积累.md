# 1) verilog基础知识 
* Verilog 中有一个特殊的运算符是 C 语言中没有的，就是位拼接运算符。用这个运算符可以把两个或多个信号的某些位拼接起来进行运算操作。拼接符出现在左边或者右边都可以，这非常的方便，有点像python一样。
```
assign a={b,c};
assign {a,b}=c;
```
* 位运算符的与、或、非与逻辑运算符逻辑与、逻辑或、逻辑非使用时候容易混淆，逻辑运算符一般用在条件判断上，位运算符一般用在信号赋值上。
* 关系(>,>=,<,<=,==,!=)+逻辑(&& || !)==>用于条件判断
* 位运算符(& | ~ ^)用于信号赋值
* 归约运算符(&, ~&, |, ~|, ^, ~^)使用非常方便
* 比较简单的组合逻辑推荐使用 assign 语句，比较复杂的组合逻辑推荐使用 always 语句。像if/else，case/endcase语句只能用在always中。
* 在**组合逻辑**中，if 或者 case 语句不完整的描述。注意，是**组合逻辑**！只有不带时钟的 always 语句 if 或者 case 语句不完整才会产生 latch，带时钟的语句if 或者 case 语句不完整描述不会产生 latch
* casex的用法：可以用?作为通配符。例如优先级编码中。
```
always @(*)
begin 
casex ({d3,d2,d1,d0})
4'B1??? : out_temp=3'b0_11; //可用?来标识x或z。
4'B01?? : out_temp=3'b0_10;
4'B001? : out_temp=3'b0_01;
4'B0001 : out_temp=3'b0_00; 
4'B0000 : out_temp=3'b1_00; //输入无效
endcase
end
```
* 当需要按照流程或者步骤来完成某个功能时，用状态机。实际应用中三段式状态机使用最多，因为三段式状态机将组合逻辑和时序分开，使代码看上去更加清晰易懂，提高了代码的可读性，推荐大家使用三段式状态机。（野火用的是新式2段，更为简洁）
* Verilog 语法中的 localparam 代表的意思同样是参数定义，用法和 parameter 基本一致，区别在于 parameter 定义的参数可以做例化，而 localparam 定义的参数是指本地参数，上层模块不可以对 localparam 定义的参数做例化。
* Verilog可以定义signed类型，这样可以直接使用负数和算术移位。这个是可以综合的。因此不需要手动费劲的去做负数补码的转换。例如如下的rom模块：
```verilog
module rom_signed(
    input clk,
    input rst_n,
    input [2:0] addr,
    output reg signed [7:0] data,
    output wire signed [7:0] data_half,
    output wire signed [7:0] data_half2      
    );

always @(posedge clk or negedge rst_n)
if(rst_n==0)
    data<=8'd0;
else
    case(addr)
        0: data<=-100;
        1: data<=-90;
        2: data<=-80;
        3: data<=0;
        4: data<=10;
        5: data<=20;
        6: data<=30;
        7: data<=40;
    endcase 
    
assign  data_half=data>>>1;    //算法移位，因为是signed类型，高位会补符号位
assign  data_half2=data>>1;    //逻辑移位，高位补0       
endmodule
```
* 注意Verilog的2位数组要这样写, 2个维度都要给出起始和结束
```verilog
reg [7:0] rom[0:1023];
```

# 2) verilog编程规范
* RTL 级别代码里面不使用 initial 语句，仿真代码除外；
* 由于不同的解释器对于 TAB 翻译不一致，所以建议不使用 TAB，全部使用空格。
* 一个 always 需要配一个 begin 和 end；
* 纯延迟打拍信号使用_dly 作为后缀。

## 3) inout端口
* inout端口只能被定义为wire型，只能用assign赋值。
* 以下是典型用法  
```verilog
inout i2c_sda;
assign i2c_sda=(sda_en==1'b1)? i2c_sda_reg: 1'bz; //写

wire sda_in;
assign sda_in=i2c_sda; //读
```

## 4) verilog写模块收发/激励数据产生的标准套路：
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
endcase
```

* 低电平有效的信号，使用_n 作为信号后缀；异步信号，使用_a 作为信号后缀；
