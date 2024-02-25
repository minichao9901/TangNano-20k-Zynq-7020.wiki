# 手搓qspi接口，封装成AXI4‐ip，用zynq驱动
# 说明
* gc9b71是格科公司的小尺寸lcd_driver驱动芯片, 支持qspi接口
* 手头的这款屏尺寸是1.89寸，分辨率是320x386，采用qspi接口驱动
* 这个模组的引脚定义如下
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8f962945-dbc6-47d6-a989-317b8d6a3351)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/21d5c03e-5248-446e-a87c-a28c79046a3f)

# qspi模块代码
## 代码的构思过程
* 1.1整体代码框架参考的是之前写的fmc16结构，也就是全局状态机+局部线性序列机的方式
* 几个状态？IDLE，SEND_CMD, SEND_DATA, SEND_WAIT
* 几个控制信号？xfer_start/xfer_end
* 几个计数器？lsm_cnt/xfer_cnt
* 线性序列机节拍行为如下
* 图1：只发command。这种应用在qspi flash读写中，不会用在qspi-lcd中。
<img width="433" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e26fe36d-3ff1-4de5-838b-2cc7c31e993f">

* 图2：发command+addr。这种会应用到qspi-lcd中，其中command是0x02/32，addr则是24'h00xx00，这里xx是真正的cmd
<img width="433" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a7447ac9-8f56-46ec-a056-3bdea6c8203a">

* 图3：1wire模式发command+addr+data
<img width="484" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/38e2c828-6054-4909-baf3-bc9f11f1ded3">

* 图4：4wire模式发command+addr+data，一般用于发图
<img width="484" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e67de40a-8e58-4545-ba10-8a3fbc6f71b8">

## 代码
```verilog
`timescale 1ns / 1ps
module qspi(
    input sys_clk,
    input sys_rst_n,
    
    (*mark_debug="true"*)input xfer_start,
    (*mark_debug="true"*)output reg xfer_end,
    
    (*mark_debug="true"*)input [7:0] cmd,
    (*mark_debug="true"*)input [23:0] addr,
    (*mark_debug="true"*)input [7:0] data_in, 
    (*mark_debug="true"*)input [17:0] length, /*0=>cmd, 1=>addr, >=2=>data. real_datalen=length-1*/
    (*mark_debug="true"*)input mode,  /*0: 1wire, 1: 4wire*/
    
    (*mark_debug="true"*)output reg csx,
    (*mark_debug="true"*)output reg sck,
    (*mark_debug="true"*)output reg [3:0] do
    );
    
reg [6:0] lsm_cnt;

parameter IDLE=2'b00;
parameter SEND_CMD=2'b01;
parameter SEND_DATA=2'b10;
parameter SEND_WAIT=2'b11;

reg [1:0] state;
reg [17:0] xfer_cnt;

always @(posedge sys_clk or negedge sys_rst_n)
if(sys_rst_n==0)
    state<=IDLE;
else case(state)
    IDLE: if(xfer_start) 
            state<=SEND_CMD;
    SEND_CMD: if(xfer_end && (xfer_cnt==0||xfer_cnt==1))
                state<=IDLE;
              else if(xfer_end)
                state<=SEND_WAIT;
    SEND_DATA: if(xfer_end && xfer_cnt==2)
                state<=IDLE;
               else if(xfer_end)
                state<=SEND_WAIT;
    SEND_WAIT: if(xfer_start)
                state<=SEND_DATA;
    default: state<=IDLE;
endcase

always @(posedge sys_clk or negedge sys_rst_n)
if(sys_rst_n==0)
    xfer_cnt<=18'd0;
else if(state==IDLE && xfer_start)
    xfer_cnt<=length;
else if(state==SEND_DATA && xfer_end)
    xfer_cnt<=xfer_cnt-1;

    
always @(posedge sys_clk or negedge sys_rst_n)
if(sys_rst_n==0)
    lsm_cnt<=0;
else if(state==IDLE || state==SEND_WAIT)
    lsm_cnt<=0;  
else
    lsm_cnt<=lsm_cnt+1;
 
always @(posedge sys_clk or negedge sys_rst_n)
if(sys_rst_n==0) begin
    csx<=1;
    sck<=0;
    do<=4'h0;
end
else case(state)
    IDLE: begin csx<=1; sck=0; end  //begin and final state
    SEND_CMD: begin            
         if(length==0)
             case(lsm_cnt)
                0:  begin csx<=0;end
                1:  begin do[0]<=cmd[7];end
                2:  begin sck<=1;end     
                3:  begin do[0]<=cmd[6]; sck<=0; end
                4:  begin sck<=1;end      
                5:  begin do[0]<=cmd[5]; sck<=0; end
                6:  begin sck<=1;end     
                7:  begin do[0]<=cmd[4]; sck<=0; end
                8:  begin sck<=1;end    
                9:  begin do[0]<=cmd[3]; sck<=0; end
                10: begin sck<=1;end     
                11: begin do[0]<=cmd[2]; sck<=0; end
                12: begin sck<=1;end      
                13: begin do[0]<=cmd[1]; sck<=0; end
                14: begin sck<=1;end     
                15: begin do[0]<=cmd[0]; sck<=0; end
                16: begin sck<=1;end      
//                17: begin csx<=1;end                                                                                
            endcase 
        else
             case(lsm_cnt)
                0:  begin csx<=0;end
                1:  begin do[0]<=cmd[7];end
                2:  begin sck<=1;end     
                3:  begin do[0]<=cmd[6]; sck<=0; end
                4:  begin sck<=1;end      
                5:  begin do[0]<=cmd[5]; sck<=0; end
                6:  begin sck<=1;end     
                7:  begin do[0]<=cmd[4]; sck<=0; end
                8:  begin sck<=1;end    
                9:  begin do[0]<=cmd[3]; sck<=0; end
                10: begin sck<=1;end     
                11: begin do[0]<=cmd[2]; sck<=0; end
                12: begin sck<=1;end      
                13: begin do[0]<=cmd[1]; sck<=0; end
                14: begin sck<=1;end     
                15: begin do[0]<=cmd[0]; sck<=0; end
                16: begin sck<=1;end   
                                  
                17: begin do[0]<=addr[23]; sck<=0; end
                18: begin sck<=1;end      
                19: begin do[0]<=addr[22]; sck<=0; end
                20: begin sck<=1;end     
                21: begin do[0]<=addr[21]; sck<=0; end
                22: begin sck<=1;end    
                23: begin do[0]<=addr[20]; sck<=0; end
                24: begin sck<=1;end     
                25: begin do[0]<=addr[19]; sck<=0; end
                26: begin sck<=1;end      
                27: begin do[0]<=addr[18]; sck<=0; end
                28: begin sck<=1;end     
                29: begin do[0]<=addr[17]; sck<=0; end    
                30: begin sck<=1;end     
                31: begin do[0]<=addr[16]; sck<=0; end
                32: begin sck<=1;end      
                33: begin do[0]<=addr[15]; sck<=0; end
                34: begin sck<=1;end     
                35: begin do[0]<=addr[14]; sck<=0; end
                36: begin sck<=1;end    
                37: begin do[0]<=addr[13]; sck<=0; end
                38: begin sck<=1;end     
                39: begin do[0]<=addr[12]; sck<=0; end
                40: begin sck<=1;end      
                41: begin do[0]<=addr[11]; sck<=0; end
                42: begin sck<=1;end     
                43: begin do[0]<=addr[10]; sck<=0; end    
                44: begin sck<=1;end   
                
                45: begin do[0]<=addr[9]; sck<=0; end
                46: begin sck<=1;end      
                47: begin do[0]<=addr[8]; sck<=0; end
                48: begin sck<=1;end     
                49: begin do[0]<=addr[7]; sck<=0; end
                50: begin sck<=1;end    
                51: begin do[0]<=addr[6]; sck<=0; end
                52: begin sck<=1;end     
                53: begin do[0]<=addr[5]; sck<=0; end
                54: begin sck<=1;end      
                55: begin do[0]<=addr[4]; sck<=0; end
                56: begin sck<=1;end     
                57: begin do[0]<=addr[3]; sck<=0; end    
                58: begin sck<=1;end     
                59: begin do[0]<=addr[2]; sck<=0; end
                60: begin sck<=1;end      
                61: begin do[0]<=addr[1]; sck<=0; end
                62: begin sck<=1;end     
                63: begin do[0]<=addr[0]; sck<=0; end
                64: begin sck<=1;end    
//                65: begin csx<=1;end                                                                                                                           
            endcase  
     end
     
     SEND_DATA: begin
            if(mode==0)
                 case(lsm_cnt)
                    0:  begin do[0]<=data_in[7];end
                    1:  begin sck<=1;end     
                    2:  begin do[0]<=data_in[6]; sck<=0; end
                    3:  begin sck<=1;end      
                    4:  begin do[0]<=data_in[5]; sck<=0; end
                    5:  begin sck<=1;end     
                    6:  begin do[0]<=data_in[4]; sck<=0; end
                    7:  begin sck<=1;end    
                    8:  begin do[0]<=data_in[3]; sck<=0; end
                    9:  begin sck<=1;end     
                    10: begin do[0]<=data_in[2]; sck<=0; end
                    11: begin sck<=1;end      
                    12: begin do[0]<=data_in[1]; sck<=0; end
                    13: begin sck<=1;end     
                    14: begin do[0]<=data_in[0]; sck<=0; end
                    15: begin sck<=1;end  
                endcase    
           else
                 case(lsm_cnt)
                    0:  begin do[3:0]<=data_in[7:4];end
                    1:  begin sck<=1;end     
                    2:  begin do[3:0]<=data_in[3:0]; sck<=0; end
                    3:  begin sck<=1;end       
                endcase                                                      
     end   
     SEND_WAIT: sck<=0;
        
endcase

//xfer_end要单独产生，因为它只占一个aclk脉宽，与其它信号不一样
always @(posedge sys_clk or negedge sys_rst_n)
if(sys_rst_n==0) begin
    xfer_end<=0;
end
else if(state==SEND_CMD && length==0 && lsm_cnt==17)
    xfer_end<=1;
else if(state==SEND_CMD && length>0 && lsm_cnt==65)
    xfer_end<=1;    
else if(state==SEND_DATA && mode==0 && lsm_cnt==16)
    xfer_end<=1;
else if(state==SEND_DATA && mode==1 && lsm_cnt==4)
    xfer_end<=1;    
else
    xfer_end<=0; 
    
endmodule
```

接口部分
```verilog
		// Users to add ports here
        output csx,
        output sck,
        output [3:0] dout,

        output xfer_start,
        output xfer_end, 
		// User ports ends
```

寄存器读写部分
```verilog
	always @( posedge S_AXI_ACLK )
	begin
	  if ( S_AXI_ARESETN == 1'b0 )
	    begin
	      slv_reg0 <= 0;
	      slv_reg1 <= 0;
	      slv_reg2 <= 0;
	      slv_reg3 <= 0;
	      slv_reg4 <= 0;
	      slv_reg5 <= 0;
	      slv_reg6 <= 0;
	      slv_reg7 <= 0;
	    end 
	  if(xfer_end) begin
	       slv_reg6<=32'h1;
	  end 	

	// Add user logic here
    reg xfer_start;
    always @( posedge S_AXI_ACLK )
    if ( S_AXI_ARESETN == 1'b0 )
        xfer_start<= 0;
    else
        xfer_start <= (slv_reg_wren && axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB]==3'h0)? 1:0;      
        
    qspi qspi_inst (
       // Input Ports - Single Bit
       .sys_clk       (S_AXI_ACLK),    
       .sys_rst_n     (S_AXI_ARESETN),  
       .xfer_start    (xfer_start),       
       // Input Ports - Busses
       .cmd(slv_reg1[7:0]),
       .addr(slv_reg2[23:0]),
       .data_in (slv_reg3[7:0]),
       .length  (slv_reg4[17:0]),
       .mode(slv_reg5[0]),
       // Output Ports - Single Bit
       .csx           (csx),        
       .sck           (sck),            
       .xfer_end      (xfer_end),   
       // Output Ports - Busses
       .do     (do)   
       // InOut Ports - Single Bit
       // InOut Ports - Busses
    ); 
	// User logic ends
```