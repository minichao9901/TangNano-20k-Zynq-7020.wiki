# 硬件设计过程
## 拖一个microblaze出来，点击Run Block Automation向导，按如下勾选，于是就生成了microblaze小系统
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/37db07dc-292c-421b-94cd-ecfd1d916213)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0f0be64b-026e-43e4-95fd-95de5bb1ae79)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/cf6f0c05-49b8-4638-8425-59ab0d8c3173)

## 接着，再拖一个uartlite出来，波特率设置为115200，然后继续点击Run Block Automation向导，让其自动连线，并生成rst_n端口
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a781195a-4105-4f16-98aa-4ae9f781dad9)

## 于是，一个最小系统生成了。注意修改clk, rst_n名字。注意concat的输入端口不能浮空（否则到时候产生不了bsp）。剩下的工作就是产生bitstream了。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8eac5fde-e32b-4b10-a788-374285509036)

# 软件设计
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/889a6f7f-ee04-4b47-86ef-4cccd5df5738)

软件很简单。

# 固化到flash
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3e2a3a50-ce22-4ff1-9deb-aa1d8b15829b)

首先选择Program FPGA，选择Generate就可以了，生成download.bit

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/783aa2ff-289e-43f1-a5c5-10a8b4d38268)
接着选择Program Flash，如图所示下载download.bit

# 效果：重新上电后，正常运行。
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/192bc49f-9eea-4210-a4d1-517b9303bb0c)

# 说明
这里同样的方法，在vivado2018.3版本中，固化不能工作，原因不清楚。
