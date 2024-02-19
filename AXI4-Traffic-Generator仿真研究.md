# 仿真环境搭建，创建HDL Wrapper
图中的几个信号，是输入信号，需要给激励。  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/02ab5c31-a0ba-44e8-905e-b9de3f10f321)

# addr.coe和data.coe文件的创建
点击edit，可以创建模板。创建好模板后，然后修改里面的内容就很方便了。甚至可以用excel表创建。  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9b57ec31-3207-4ba1-b4bf-cd5687b4e61d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e91b8b00-6023-4555-a281-3e64e9b5e9ca)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/76f6bd3b-afee-42f4-9676-d0eec7baedb9)

# 创建tb.v
```verilog
`timescale 1ns / 1ps

module tb(

    );

reg sys_clk;
reg sys_rst_n;

initial sys_clk=0;
always #20 sys_clk=~sys_clk;

initial begin
sys_rst_n=0;
#1000;
sys_rst_n=1;
end

system_wrapper u_system_wrapper
   (.m_axi_lite_ch1_awready_0(1'd1),
    .m_axi_lite_ch1_bresp_0(2'd0),
    .m_axi_lite_ch1_bvalid_0(1'd1),
    .m_axi_lite_ch1_wready_0(1'd1),
    .sys_clk(sys_clk),
    .sys_rst_n(sys_rst_n));     
      
endmodule

```

# 启动仿真
可以看到几个valid信号都是1个周期宽度的脉冲信号  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/79ddce79-552a-412b-bbd1-3b6da07656bc)
