# D1 框图
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e0e1200c-e7f0-4c1e-b589-c01fdbcb5997)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8746418c-2501-4180-8978-6cc36e95c2f2)

简化框图与完整框图

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/13c21f0e-f241-4fb8-b7bd-279dabde04a2)

# D2 产生bitstream后，直接用sdk的xcst控制
# D3 DMA在stream fifo与bram之间读写数据
寄存器配置，注意数量差异。读写memory是u32计数，dma传输是byte计数，差了4倍。
```
mwr 0xC0000000 0x87654321 8
mrd 0xC0000000 8
mwr 0x41E00000 0x00010003
mwr 0x41E00030 0x00010003
mwr 0x41E00018 0xC0000000
mwr 0x41E00048 0xC0001000
mwr 0x41E00058 32
mwr 0x41E00028 32
mrd 0x41E00000 30
mrd 0xC0001000 8
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a0bd9f9c-03ab-4812-8143-7a5b4c0798ba)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d6aefa31-181e-4502-afdd-2e44215c1bdf)

结果正确。
说明，mwr 0x41E00000 0x00010003和mwr 0x41E00030 0x00010003非常重要，不能省，否则触发不了dma。折腾了很久。

# D4 DMA在stream fifo与ddr之间读写数据
```
mwr 0x10000000 0x87654321 8
mrd 0x10000000 8
mwr 0x41E00000 0x00010003
mwr 0x41E00030 0x00010003
mwr 0x41E00018 0x10000000
mwr 0x41E00048 0x10001000
mwr 0x41E00058 32
mwr 0x41E00028 32
mrd 0x41E00000 30
mrd 0x10001000 8
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/d280b3bf-51a2-4435-a757-e2b92d18c03c)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/bb21d1cf-87e1-43a7-9555-e1b3eb02b4cb)

结果正确。

# D5 从ddr->fifo，然后从fifo->bram
```
mwr 0x10000000 0x12345678 8
mrd 0x10000000 8
mwr 0x41E00000 0x00010003
mwr 0x41E00030 0x00010003
mwr 0x41E00018 0x10000000
mwr 0x41E00048 0xc0000000
mwr 0x41E00058 32
mwr 0x41E00028 32
mrd 0x41E00000 30
mrd 0xc0000000 8
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c7ced99b-e6b4-43ad-aab5-b157c8bd71be)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/01f87de2-e8d5-48ae-9b79-c131f4cf3030)

结果正确。

# D6 简化框图，去掉zynq，只用jtag2axi控制
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b1fd696c-b529-4f2f-8960-ab309a3da500)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e417e1d3-3374-45b3-a903-9b01486c515c)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/03c54943-5da4-4a8d-894b-aa7316d2ffac)

# D7 DMA在stream fifo与bram之间读写数据
```
mwr 0xC0000000 0x87654321 8
mrd 0xC0000000 8
mwr 0x41E00000 0x00010003
mwr 0x41E00030 0x00010003
mwr 0x41E00018 0xC0000000
mwr 0x41E00048 0xC0001000
mwr 0x41E00058 32
mwr 0x41E00028 32
mrd 0x41E00000 30
mrd 0xC0001000 8
```

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/17bcddce-5d6f-4964-828b-e68c2e2e8ddf)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f6bb5a1-845a-4eac-b4d0-d6080e6dc6d3)

结果正确。

# D8 总结
* mwr 0x41E00000 0x00010003和mwr 0x41E00030 0x00010003非常重要，不能省，否则触发不了dma。折腾了很久。
* 当使用zynq的ddr时，整个系统建议使用zynq产生的PL时钟。当时因为没有使用，出现了异常情况，jtag2axi访问不了任何内容。