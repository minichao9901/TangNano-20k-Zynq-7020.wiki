# 手搓qspi接口，封装成AXI4‐ip，用zynq驱动
# 说明
* gc9b71是格科公司的小尺寸lcd_driver驱动芯片, 支持qspi接口
* 手头的这款屏尺寸是1.89寸，分辨率是320x386，采用qspi接口驱动
* 这个模组的引脚定义如下
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8f962945-dbc6-47d6-a989-317b8d6a3351)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/21d5c03e-5248-446e-a87c-a28c79046a3f)

# qspi模块代码
## 代码的构思过程
* 1.1整体代码框架参考的是之前写的fmc16结构，也就是全局状态机+局部线性序列机的方式
* 几个状态？IDLE，SEND_CMD, SEND_DATA, SEND_WAIT
* 几个控制信号？xfer_start/xfer_end
* 几个计数器？lsm_cnt/xfer_cnt
* 线性序列机节拍行为如下
* 图1：只发command。这种应用在qspi flash读写中，不会用在qspi-lcd中。
<img width="433" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e26fe36d-3ff1-4de5-838b-2cc7c31e993f">

* 图2：发command+addr。这种会应用到qspi-lcd中，其中command是0x02/32，addr则是24'h00xx00，这里xx是真正的cmd
<img width="433" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a7447ac9-8f56-46ec-a056-3bdea6c8203a">

* 图3：1wire模式发command+addr+data
<img width="484" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/38e2c828-6054-4909-baf3-bc9f11f1ded3">

* 图4：4wire模式发command+addr+data，一般用于发图
<img width="484" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e67de40a-8e58-4545-ba10-8a3fbc6f71b8">
