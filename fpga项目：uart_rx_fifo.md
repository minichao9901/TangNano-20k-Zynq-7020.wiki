# 设计和验证框图
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ddcd9a09-f717-4b7a-b54c-04bcef6c3a2d)

# uart_rx_wrapper.v (uart_rx+fifo)
<img width="539" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7be7b0cb-2716-4597-b5df-7a1f2c1d120b">

```verilog
`timescale 1ns / 1ps

module uart_rx_wrapper(
    input clk,
    input rst_n,
    
    output [7:0] dout,
    input rd_en,
    
    output full,
    output almost_full,
    output empty,
    output almost_empty,
    input rx
    );
    
    wire [8 : 0] data_count; 
    wire [7:0] din;      
    
    uart_rx uart_rx_inst
    (
        .sys_clk(clk),
        .sys_rst_n(rst_n),
        .po_data(din),
        .po_flag(xfer_vld),
        .rx(rx)
    );    
    
    assign wr_en=xfer_vld && (~full);  
    
    fifo_generator_0 your_instance_name (
      .clk(clk),                    // input wire clk
      .din(din),                    // input wire [7 : 0] din
      .wr_en(wr_en),                // input wire wr_en
      .rd_en(rd_en),                // input wire rd_en
      .dout(dout),                  // output wire [7 : 0] dout
      .full(full),                  // output wire full
      .almost_full(almost_full),    // output wire almost_full
      .empty(empty),                // output wire empty
      .almost_empty(almost_empty),  // output wire almost_empty
      .data_count(data_count)      // output wire [8 : 0] data_count
    ); 
endmodule

```

# syn_uart_rx_fifo_wrapper2.v
```verilog
```