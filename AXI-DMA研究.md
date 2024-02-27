# ILA抓取的stream端的波形
## mm2s
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8d172ea6-ab2c-4bba-bf8d-f5e9886b0ea1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/993efde5-9d75-4a46-8df2-7121dceaa35f)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8fb576ab-d9de-49b1-b5be-1644aa6d2ffe)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b1053f39-fb37-4833-9d9f-1b78f506d37c)

可以清楚看到，读memory期间，一次性读了256个bytes，共64个word。在整个读数据期间，tvalid一直有效，读完之后tlast信号变为1，产生了mm2s_introut中断信号。

## s2mm

# 用xsct分析dma的寄存器配置情况
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dc6cd0f2-1a83-4452-94f5-99627a38c088)
对比寄存器手册知道：
MM2S_DMA_CR的RS=1, IOC_IrqEn=1, Dly_IrqEn=1, Err_IrqEn=1。 IRQThreshold=0x1（默认值）
MM2S_SA=0x12000000
S2MM_DMA_CR的RS=1, IOC_IrqEn=1, Dly_IrqEn=1, Err_IrqEn=1。 IRQThreshold=0x1（默认值）
S2MM_SA=0x14000000

源寄存器和目的寄存器的内容：
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/93cdadc3-66c5-4fdf-b427-d4874c124a5d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/27303f92-818d-455e-ae69-5112785fd027)

从这里看，src的内容没有被正确写入dest，因此print failed了。