# ILA抓取的波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8d172ea6-ab2c-4bba-bf8d-f5e9886b0ea1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/993efde5-9d75-4a46-8df2-7121dceaa35f)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8fb576ab-d9de-49b1-b5be-1644aa6d2ffe)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b1053f39-fb37-4833-9d9f-1b78f506d37c)

可以清楚看到，读memory期间，一次性读了256个bytes，共64个word。在整个读数据期间，tvalid一直有效，读完之后tlast信号变为1，产生了mm2s_introut中断信号。