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
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4ec759fa-4864-4017-8ce3-e6ed6d0babd0)


从波形看，fifo最先写入的是0,2,4,6,8,16,18
注意fifo的写入是没有延时的。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6569a2b9-5aa4-4453-80b2-05aed0e8decf)

从波形看，fifo读出的分别是0,2,4,6,8,16,18。
注意fifo的读出有1个cycle的延时

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/bd3df1de-efc6-415e-86a4-31f1936044d8)

fifo最后写入的非零值是4162（从rom读出的）

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6d36f02f-f6d4-4230-a64a-3a49d0e2e6bf)

fifo最后读出的非零值是4162，此时fifo还剩525个值