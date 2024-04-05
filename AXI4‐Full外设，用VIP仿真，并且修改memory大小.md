# 创建AXI-Full的IP
默认位宽32bits，默认最大容量只能选择1024bytes。后面我们手动修改网表，让容量变为4096bytes。

# 打开ip，修改位宽。一共4个地方需要修改。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/88f8ad53-0c6e-4e4d-9180-25581acc1d80)

这里从10修改为12  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2ffebc1b-e953-4ca5-b52d-72d329d564c9)

这里也要从10修改为12  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/aa378fab-ab64-44cb-9839-76dc4dcdd6c7)

这里从7修改为9  

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/88e49cbe-8d89-4b6d-94c0-32cd370b4260)

这里从255修改为1023

# 修改完了后，用VIP仿真
testbench修改的部分，
我们增加了2次写，2次读。注意读/写的地址。
burst每次最大只能256。
```verilog
task automatic S_AXI_TEST;  
begin   
#1; 
   for(int i = 0; i < 256; i++) begin 
     mtestWDataF[i*32+:32] = i+32'h11223344; 
   end 
   $display("Sequential write transfers example similar to  AXI BFM WRITE_BURST method starts"); 
   mtestID = 0; 
   mtestADDR = 0; 
   mtestBurstLength = 255; 
   mtestDataSize = xil_axi_size_t'(xil_clog2(32/8)); 
   mtestBurstType = XIL_AXI_BURST_TYPE_INCR;  
   mtestLOCK = XIL_AXI_ALOCK_NOLOCK;  
   mtestCacheType = 0;  
   mtestProtectionType = 0;  
   mtestRegion = 0; 
   mtestQOS = 0; 
   result_slave = 1; 
   for(int i = 0; i < 255;i++) begin 
     mtestWUSER = 'h0; 
   end  
   mst_agent_0.AXI4_WRITE_BURST( 
       mtestID, 
       mtestADDR, 
       mtestBurstLength, 
       mtestDataSize, 
       mtestBurstType, 
       mtestLOCK, 
       mtestCacheType, 
       mtestProtectionType, 
       mtestRegion, 
       mtestQOS, 
       mtestAWUSER, 
       mtestWDataF, 
       mtestWUSER, 
       mtestBresp 
     );  
 
   mtestADDR = 256*4;   
   for(int i = 0; i < 256; i++) begin 
     mtestWDataF[i*32+:32] = i+32'h55667788; 
   end      
   mst_agent_0.AXI4_WRITE_BURST( 
       mtestID, 
       mtestADDR, 
       mtestBurstLength, 
       mtestDataSize, 
       mtestBurstType, 
       mtestLOCK, 
       mtestCacheType, 
       mtestProtectionType, 
       mtestRegion, 
       mtestQOS, 
       mtestAWUSER, 
       mtestWDataF, 
       mtestWUSER, 
       mtestBresp 
     );         
     $display("Sequential write transfers example similar to  AXI BFM WRITE_BURST method completes"); 
     $display("Sequential read transfers example similar to  AXI BFM READ_BURST method starts"); 
     mtestID = 0; 
     mtestADDR = 0; 
     mtestBurstLength = 255; 
     mtestDataSize = xil_axi_size_t'(xil_clog2(32/8)); 
     mtestBurstType = XIL_AXI_BURST_TYPE_INCR;  
     mtestLOCK = XIL_AXI_ALOCK_NOLOCK;  
     mtestCacheType = 0;  
     mtestProtectionType = 0;  
     mtestRegion = 0; 
     mtestQOS = 0; 
     mst_agent_0.AXI4_READ_BURST ( 
       mtestID, 
       mtestADDR, 
       mtestBurstLength, 
       mtestDataSize, 
       mtestBurstType, 
       mtestLOCK, 
       mtestCacheType, 
       mtestProtectionType, 
       mtestRegion, 
       mtestQOS, 
       mtestARUSER, 
       mtestRDataF, 
       mtestRresp, 
       mtestRUSER 
       ); 
     
     mtestADDR=256*4;  
     mst_agent_0.AXI4_READ_BURST ( 
       mtestID, 
       mtestADDR, 
       mtestBurstLength, 
       mtestDataSize, 
       mtestBurstType, 
       mtestLOCK, 
       mtestCacheType, 
       mtestProtectionType, 
       mtestRegion, 
       mtestQOS, 
       mtestARUSER, 
       mtestRDataF, 
       mtestRresp, 
       mtestRUSER 
       );        
     $display("Sequential read transfers example similar to  AXI BFM READ_BURST method completes"); 
     COMPARE_DATA(mtestWDataF,mtestRDataF); 
     $display("Sequential read transfers example similar to  AXI VIP READ_BURST method completes"); 
     $display("---------------------------------------------------------"); 
     $display("EXAMPLE TEST S00_AXI: PTGEN_TEST_FINISHED!"); 
     if ( result_slave ) begin                    
       $display("PTGEN_TEST: PASSED!");                  
     end    else begin                                       
       $display("PTGEN_TEST: FAILED!");                  
     end                                
     $display("---------------------------------------------------------"); 
  end 
endtask
```

# 波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f12e52d3-098e-455f-910d-60b176108a70)

可以看到，ip里面它是把1024x32的地址空间拆分为4个1024x8的地址空间。每个1024x8的地址空间用一个reg [7:0] mem [0:1023] 实现。
因此：
{mem3[i], mem2[i], mem1[i], mem0[i]}=wdata;
rdata={mem3[i], mem2[i], mem1[i], mem0[i]}

从下面的图可以看到
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3c299c55-2310-479c-9d3d-c56a9d6ebd54)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/afa8937b-693c-42f5-8806-472b12d0ac72)

这个是mem3的数据写入。第一次写入的全是11，第二次写入的全是55。