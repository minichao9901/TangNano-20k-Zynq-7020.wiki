# D1 testbench
* 使用自定义的clk_rst_gen模块（以后可以经常使用）
* 用binary counter模块产生rom地址，以及fifo的rd_en/wr_en信号
* block memory配置为single-port-rom的形式
* 将rom读出的数据发送给fifo
* 每个周期rom会读出1个数据，每2个周期fifo会写入1个数据，每4个周期fifo会读出一个数据

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ff0dfb68-83f3-4e23-b139-a4fec2f3e50a)

# D2 rom的波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d47c1ae1-4f3c-4965-a091-7d9abb77df6e)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/2ac06ef8-cf14-46d7-bf27-a51816efba46)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5ef33586-652f-45c5-a2aa-8be0d010c81d)


.coe后缀格式文件的产生，可以用excel表。注意rom的读延迟是2个cycle。

# D3 fifo的波形

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e443fb3d-26ca-4ef9-bf93-393e4a912570)


从波形看，fifo最先写入的是1286,1300,1304,...
注意fifo的写入是没有延时的。fifo写入后count值变化，相对写入pulse延迟了1拍。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c571ce99-c1c9-48b1-97ed-af8719b9830e)


从波形看，fifo读出的分别是1286,1300,1304,...
fifo的读出有1个cycle的延时。fifo读出后count值变化，相对读出pulse延迟了1拍。
既读又写的时候，count值不变，合理。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/80f70072-5745-4177-bb7a-7488b8f9713e)

当count=0时产生empty。这个时候如果发生既写又读，可以看到读出不成功，但写入成功，因此count变成1.