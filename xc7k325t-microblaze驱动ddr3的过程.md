# 第1步，调1个clock_wizard出来
* 输入50MHz，clk1输出100MHz，clk2输出200MHz，复位选择LOW_ACTIVE
* 100MHz给mb使用，200MHz给mig使用

# 第2步，调出mb来
## 点击初始化向导（Run block Automation），设置如下（注意preset=None）
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8f3e8dd5-b878-46e1-921f-bf092d7a8830)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1fd343f3-4eee-4608-9efc-2a8808de57c2)

## 点击ok后自动完成mb的调用和连线。到此，一个mb的小系统基本形成了
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e35ef3f2-6b07-480a-b1cc-50ab1266460f)

# 第3步，调出mig出来，配置页有点多。关键的配置点其实就是时钟，如下
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/30cfa9ea-57e2-4119-84b3-8746873be654)
这个是内部phy工作时钟，是内部pll的输出

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/547f334f-3b8e-4b13-a204-65bc68371ab4)
这是接口时钟，也就是pll的输入时钟。这个可以随意选，这里选择200MHz，也可以选择100MHz（最低100MHz）。这个时钟由clock_wizard提供。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0f1f97c5-c1d8-4db8-bda6-918d351977fa)
由于sys_clk（就是前面的pll的输入时钟），我们是由内部的clock_wizard提供，属于是内部提供，因此不需要buffer。（如果是直接由IO提供，那么需要buffer）
这里有个reference clock，是用作DELYCTRL的校准时钟。它固定为200MHz，由于sys_clk设置为200MHz，于是这里可以选择直接使用sys_clk。这样symbol就没有ref_clk这个pin。
不使用XADC监测

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5dac1f7f-9b9b-4826-ba51-c9936924817d)
引脚分配，这里选择直接read XDF文件，之后点击Validate

# 第4步，连接mig相关的信号，点击Run Connection Automation
## 先让其连总线，注意只勾选mig的AXI_S，mig时钟选择clock_wizard的200MHz
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3f8837fc-aecb-495b-b45f-c78a6a729061)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4d5508ef-09ba-46b8-959c-c8cd4b3c74fd)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/551fc947-f339-4bb0-af94-2a9be77068f5)

## 接着，继续点Run Connection Automation，处理时钟复位问题。先生成clk和rst_n的pin
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c1da7507-80c0-4ca8-9b9e-6fad16ed2490)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/e5a82b56-0fff-494e-9b27-a2def650f957)

## 接着，继续点Run Connection Automation，继续处理时钟复位问题。选择合适的时钟和复位源
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f59ad476-5a61-40d1-9f36-49922bf61442)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b7031ed4-224c-4645-ac7a-af0b1cce6e61)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/09403567-293e-48e9-80c7-f409a1b3b7a8)
