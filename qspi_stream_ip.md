```verilog
    reg [31:0] regx1 [0:15];    
    always @(*)
    begin
        for (i = 0; i < 16; i = i + 1) begin
            regx1[i]=fifo_dout[32*i+:32];   
        end         
    end 
```