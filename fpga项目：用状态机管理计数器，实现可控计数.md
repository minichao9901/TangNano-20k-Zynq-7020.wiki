# 目的
* 用状态机管理计数器。底层计数器相当于是div_cnt，顶层状态机相当于是lms_cnt。
* 一个always实现
* 更加灵活可扩展
* 可以实现one-time-counter
* 注意代码的特点，case语句没有default。否则就变成循环执行了。

# 代码1
```verilog
module tb5;
reg clk, rst_n;
initial clk=0;
always #10 clk=~clk;
initial begin
    rst_n=0;
    #1000;
    rst_n=1;
end 

//1)
reg [15:0] dly_cnt;
reg [2:0] state;

always @(posedge clk or negedge rst_n)
if(rst_n==0) begin
    dly_cnt<=0;
    state=0;
end
else case(state)
    0:  if(cnt_end) begin
            dly_cnt<=0;
            state<=1;
        end
        else
            dly_cnt<=dly_cnt+1;
//    1:  if(cnt_end) begin
//            dly_cnt<=0;
//            state<=2;
//        end
//        else
//            dly_cnt<=dly_cnt+1;      
  endcase
 
assign cnt_end=(state==0 && dly_cnt==15-1) || (state==1 && dly_cnt==31-1);  

endmodule
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5f30250b-f379-49bc-b755-6fe0e136738f)


# 代码2
```verilog
module tb5;
reg clk, rst_n;
initial clk=0;
always #10 clk=~clk;
initial begin
    rst_n=0;
    #1000;
    rst_n=1;
end 

//1)
reg [15:0] dly_cnt;
reg [2:0] state;

always @(posedge clk or negedge rst_n)
if(rst_n==0) begin
    dly_cnt<=0;
    state=0;
end
else case(state)
    0:  if(cnt_end) begin
            dly_cnt<=0;
            state<=1;
        end
        else
            dly_cnt<=dly_cnt+1;
    1:  if(cnt_end) begin
            dly_cnt<=0;
            state<=2;
        end
        else
            dly_cnt<=dly_cnt+1;      
  endcase
 
assign cnt_end=(state==0 && dly_cnt==15-1) || (state==1 && dly_cnt==31-1);  

endmodule
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e09013c9-2180-47f3-85d8-940cd4d38f69)

# 代码3：有start_pulse的情况
```verilog
module tb6;
reg clk, rst_n;
initial clk=0;
always #10 clk=~clk;
initial begin
    rst_n=0;
    #1000;
    rst_n=1;
end 

reg start_pulse;
initial begin
    start_pulse=0;
    wait(rst_n==1);
    @(posedge clk) #1 start_pulse=1;
    @(posedge clk) #1 start_pulse=0; 
end

//1)
reg [15:0] dly_cnt;
reg [2:0] state;

always @(posedge clk or negedge rst_n)
if(rst_n==0) begin
    dly_cnt<=0;
    state=0;
end
else case(state)
    0: if(start_pulse) state<=1;
    1:  if(cnt_end) begin
            dly_cnt<=0;
            state<=2;
        end
        else
            dly_cnt<=dly_cnt+1;
    2:  if(cnt_end) begin
            dly_cnt<=0;
            state<=0;
        end
        else
            dly_cnt<=dly_cnt+1;     
  endcase
 
assign cnt_end=(state==1 && dly_cnt==15-1) || (state==2 && dly_cnt==31-1);  

endmodule
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d706f58d-49f3-4e42-b204-eebb4f600d5d)

# 可见用状态机管理计数器，是一个很方便的做法，并在只用1个always就实现了。