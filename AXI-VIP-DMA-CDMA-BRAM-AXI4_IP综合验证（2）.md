# 配置
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/92e88182-ab4e-4ba7-a731-3f735870ba72)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8bc94b2e-17d3-4e74-bf73-72c3c87206a9)

DMA和CDMA的配置。设置发现，如果Stream Data Width=128，那么Memory Mapped Data Width必须大于等于128。
勾选Allow unaliged transfers

# Bram填充数据的波形
```sv
```

# DMA执行Bram<-->AXI stream ip的拷贝波形（data witdh=128)
```sv
```

# CDMA执行Bram<-->Bram的拷贝波形（data witdh=128)
```sv
```

# CDMA执行Bram<-->AXI full ip的拷贝波形（data witdh=128)
```sv
```