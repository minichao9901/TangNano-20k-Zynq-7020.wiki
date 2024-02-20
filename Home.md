```tcl
xilinx::designutils::write_template -template -verilog
```

研究计划：
* mb读写ps端的lwip
* 驱动8080的屏幕
* axi pattern generator如何使用？
* 如何给自己的ip封装一个axi外壳？
* axi spi/i2c使用，考虑用axi pattern generator和软件驱动它。
* 完成ADC_DAC例程的进一步学习
* 完成原子的剩余例程的学习
* 打印大道至简verilog书
* 打印zynq book

***

* new3 去掉local memory。目标是验证，去掉local memory之后，mb程序是否可以直接在ddr或local memory中运行？
* new3_1 基于new3，并参考了xilinx的doc，已经搞定了。最核心的其实是手动修改mb的ld文件，让vector和reset位于ddr区域。
* new4 去掉dp接口，通过dc接口接axi_gpio/axi_uartlite。目标是验证，不用dp接口，用dc接口是否可以读写外设？（不可以）
* new5 增加对HP0_DDR_LOWOCM的总线地址访问。目标是寻找为什么ocm_higher_addr不能访问？
* new6 增加对HP0_DDR_LOWOCM的总线地址访问，并修改mb的cache地址范围为0x10000000--0x1fffffff。目标是寻找寻找为什么ocm_higher_addr不能访问？
* new7 基于new6，换成GP0_DDR_LOWOCM访问
* new8 基于new7，将HP0_HIGH_OCM换成GP0_LOW_OCM。这个时候，mb的Data全部都是GP0访问，没有HP0访问。发现这种情况所有ram都可以访问到，是最好的。
* new9 去掉IC/DC接口，启动DP/IP接口，用DP/IP接口去访问外设和执行程序，看是否可以执行程序？（可以）

***

# 给AXI4_Lite模块添加产生start_pulse的信号的代码（chartgpt写的）
```verilog
// 为每个寄存器定义 start_pulse 信号
reg start_pulse_reg0;
reg start_pulse_reg1;
reg start_pulse_reg2;

// ...

// 在写使能条件下，根据寄存器地址附加生成 start_pulse 信号的逻辑
always @(posedge S_AXI_ACLK)
begin
  if (S_AXI_ARESETN == 1'b0)
  begin
    // 复位期间将所有 start_pulse 信号置为 0
    start_pulse_reg0 <= 0;
    start_pulse_reg1 <= 0;
    start_pulse_reg2 <= 0;
  end 
  else
  begin    
    // 根据写使能和地址解码生成 start_pulse 信号
    if (slv_reg_wren)
    begin
      case (axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB])
        2'h0 : start_pulse_reg0 <= 1;  // 为 slv_reg0 写入时生成 start_pulse
        2'h1 : start_pulse_reg1 <= 1;  // 为 slv_reg1 写入时生成 start_pulse
        2'h2 : start_pulse_reg2 <= 1;  // 为 slv_reg2 写入时生成 start_pulse
        // 可以继续添加其他寄存器的处理
        default : begin
                    start_pulse_reg0 <= 0;
                    start_pulse_reg1 <= 0;
                    start_pulse_reg2 <= 0;
                  end
      endcase
    end
  end
end

// 将 start_pulse 信号输出到底层子模块
assign start_pulse = {start_pulse_reg2, start_pulse_reg1, start_pulse_reg0};

```

# 假设slv_reg2寄存器用作一个标志寄存器，当底层的模块完成工作的时候，会发送一个done_pulse信号。slv_reg2寄存器如果收到done_pulse信号，就将最低位置1。请问这个代码应该如何写？
```verilog
// ...

// 假设 done_pulse 信号是从底层模块传递过来的
reg done_pulse;

// 在 AXI4-Lite 模块中检查 done_pulse 信号并更新 slv_reg2
always @(posedge S_AXI_ACLK)
begin
  if (S_AXI_ARESETN == 1'b0)
  begin
    slv_reg2[0] <= 0; // 复位期间将 slv_reg2 最低位置为 0
  end 
  else
  begin
    // 在这里检查 done_pulse 信号
    if (done_pulse)
    begin
      // 将 slv_reg2 最低位置为 1
      slv_reg2[0] <= 1;
    end
  end
end

// ...
```