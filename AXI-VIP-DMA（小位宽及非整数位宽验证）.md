# 验证目的
* stream_ip的位宽是128，我们想验证如果发送的数据<128bits怎么样？这个时候观察TLAST信号的行为。
* 我们还想验证DMA的SR寄存器，它的行为，这将为软件判断标志位提供帮助。
```v
task test_axi4_stream_ip_short;
    input [31:0] length;
    base_addr = 32'h40000000;
    
    addr = 32'h00;  data = 32'h0001_0003;  //状态清除
    master_agent.AXI4LITE_WRITE_BURST(base_addr + addr,0,data,resp);
    
    addr = 32'h30;  data = 32'h0001_0003;  //状态清除
    master_agent.AXI4LITE_WRITE_BURST(base_addr + addr,0,data,resp);
    
    addr = 32'h18;  data = 32'hC000_0000; //配置源地址
    master_agent.AXI4LITE_WRITE_BURST(base_addr + addr,0,data,resp);

    addr = 32'h28;  data = length;   //配置传输长度，以byte为单位
    master_agent.AXI4LITE_WRITE_BURST(base_addr + addr,0,data,resp);        
endtask
```

```v
task read_sr;
    input [31:0] reg_addr;
    repeat(20) begin
        master_agent.AXI4LITE_READ_BURST(reg_addr,0,data,resp);  
        $display("read sr=%x", data);
    end  
endtask
```

```v
    #40us;    
    init_bram;

    read_sr(32'h40000004); 
    #40us;
    test_axi4_stream_ip_short(10);
    #40us;
    test_axi4_stream_ip_short(20);
    #40us;
    test_axi4_stream_ip_short(16*32);  
    read_sr(32'h40000004);  
```

# 关于sr标志位的波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7ba4dc39-ee18-4917-ade5-2e3e697294b9)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/40f4a7e5-3e29-485f-be7e-90f64199e210)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b15d565e-0557-4c2a-930a-d08954a4bc24)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0299f790-c0ca-4fc5-b2f8-1f19ee438636)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5430e8a4-3f3c-4aac-8529-0eb71bbf6375)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/776ca69a-cd78-4fe7-9562-def321a4ee62)

可以看到：
1是写bram阶段，
2是读sr阶段，以及发起第一次dma传输阶段，
3是发起第二次dma传输阶段，
4是发起第三次dma传输阶段，
5是读sr阶段，

可以看到，在启动dma传输前，读取的sr是默认值（最低位Halt=1）；发起dma传输后，注意Idle位会从0-->1，因此这个位可以用来作为判断完成的标志。
注意到IOC_Irq位在完成一次dma后会变成1，该为是R/WC，必须手动写1清0，否则会一直是1，因此这个位不适合用作判断完成的标志位。

# 关于每次dma发送的波形（以下是stream_fifo两侧的波形）
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f95c46d6-dbcd-4ba8-9bb1-d766bc4d4465)
第一次dma传输（size=10bytes)，tkeep[15:0]其实就是byte_mask。可以看到tkeep=0x3ff，也就是最低10个bytes是有效的。
可见，stream的位宽是128，当发送的数据量<128bits时，是通过tkeep来决定哪些数据是有效的，这个相当的巧妙。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8b988857-e500-4b1b-b1ff-7db183fc7855)
第二次dma传输（size=20bytes)，需要拆分成2次发送。第一次发送16bytes，tkeep=0xffff用满了；第二次发送4bytes，tkeep=0x000f，只有最低4bytes有效。符合预期。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d25b61d8-aaf8-4d43-ad5e-bc9413b878a8)
第三次dma传输（size=16*32bytes)，需要拆分成32次发送。由于是整数没有小数，因此32次传输tkeep=0xffff，符合预期。

# DMA的SR寄存器，其实也可以直接从dma模块内部找到，把波形打出来
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4deea78e-cc9f-4e9d-9242-8d6476ef54db)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/85ada19a-3a14-4b87-85d9-aedb857eabb6)

1. 可以看到dmacr初始是0x0001_0002, dmasr初始是0x0000_0001，
2. 当往dmacr寄存器写入0x0001_0003之后，于是RS位=1，于是dma开始启动了。这个时候，如果放大可以看到dmasr从0x0000_0001变成0x0000_0000，也也就是Halted=0。当然，注意到其实此时产生了mm2s_halted_set/mm2s_halted_clr信号。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e919cfe2-40b2-41ae-9ac0-34d1748b8450)

3. 我们把第3次dma传输的图局部放大。很清晰了展示了整个过程。
4. 可以看到，当最后写入length寄存器的时候，就会产生mm2s_length_wren脉冲，于是启动了dma传输。这个时候会同步产生mm2s_idle_clr，于是IDLE_bit=0。
5. 当dma传输完成后，产生mm2s_idle_set和mm2s_ioc_irq_set，于是IDLE_bit=1，IOC_Irq_bit=1。由于IOC_Irq_bit第一次dma后就变成1，一直没有手动清除，因此一直维持为1。
