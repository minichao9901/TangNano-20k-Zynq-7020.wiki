# 框图
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/07016ceb-4cdc-475a-adc3-e079122220db)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/cafc8b4b-925c-47b9-8f7b-bffe6dec1eb8)

# DAC_ip
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/344c2db4-8fa4-4986-b0dc-4fc0db8ef05a)
dac_ip的波形：当fifo_count的数量达到1022后开始输出。由于dac_clk与aclk频率相同，因此读写速度一样。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6bad96ee-6e0f-43cd-b8d4-c997098316b0)
dma接口的波形，1是读取bram的axi_full接口，2是写dac_stream_ip的接口。
对于读取bram的接口，一共发生了16次burst，每次的长度是0x1f(32，这是dma_ip的设置），因此一共16x32=512个words，也就是512x4=2048 bytes，符合预期。
另外我们注意到，dma虽然读取bram的接口速度不均匀(先快后满)，但是stream的接口是比较均匀的。感觉应该是dma内部有fifo，进行了速度调节。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9c92eedb-37c4-4009-b1ec-a1b9dd9be388)
可以看到bram的综合结果，它确实是用到了2个bram，应该是做fifo用。