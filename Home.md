研究计划：
* mb读写ps端的lwip
* axi pattern generator如何使用？
* axi spi/i2c使用，考虑用axi pattern generator和软件驱动它。
* zynq读写OCM存储器，可以参考双核AMP实验(完成。这个需要对ocm_remap)
* mb如何去掉local memory，程序直接在ddr中运行？(目前不行，.vectors, .reset要处理)
* microblaze程序固化到外部qspi
* microblaze访问ps端ddr，可以zynq与microblaze相互读写（现在的问题是local memory不能去掉）
* 完成ADC_DAC例程的进一步学习
* 完成原子的剩余例程的学习
* 后面手动写spi/i2c/gpio等的时候，可以考虑使用chartgpt
* 打印大道至简verilog书
* 打印zynq book

***

* new3 去掉local memory。目标是验证，去掉local memory之后，mb程序是否可以直接在ddr或local memory中运行？
* new3_1 基于new3，并参考了xilinx的doc，已经搞定了。最核心的其实是手动修改mb的ld文件，让vector和reset位于ddr区域。
* new4 去掉dp接口，通过dc接口接axi_gpio/axi_uartlite。目标是验证，不用dp接口，用dc接口是否可以读写外设？
* new5 增加对HP0_DDR_LOWOCM的总线地址访问。目标是寻找为什么ocm_higher_addr不能访问？
* new6 增加对HP0_DDR_LOWOCM的总线地址访问，并修改mb的cache地址范围为0x10000000--0x1fffffff。目标是寻找寻找为什么ocm_higher_addr不能访问？
* new7 基于new6，换成GP0_DDR_LOWOCM访问
* new8 基于new7，将HP0_HIGH_OCM换成GP0_LOW_OCM。这个时候，mb的Data全部都是GP0访问，没有HP0访问。发现这种情况所有ram都可以访问到，是最好的。
* new9 去掉IC/DC接口，启动DP/IP接口，用DP/IP接口去访问外设和执行程序，看是否可以执行程序？
