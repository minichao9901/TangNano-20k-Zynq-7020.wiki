# 说明
* st77916是command mode
* 使用的仍然是st77903中用的qspi_ip，在byte排序上仍然是用的rgb88的排序（按byte序），其实不符合rgb565的需求（按half_word反序）。为了解决这个问题，我们在c程序中对1920x1080的原始图像做了rgb888->rgb565的处理，并对byte顺序做了调整，以适应这种情况。程序中有说明。
* st77916的模组引脚如下：
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c8fd20d5-2b1f-4700-8539-1faf3f3c76f8)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3cf49634-3858-4db3-940c-09ee4108d861)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5da2321d-2a0a-4f17-903e-9a1094e3cd22)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/002f08de-6aaa-4350-bd33-83d3a2033928)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ed246427-aa0a-4251-ad58-7f3b3b3f85ff)

# bd说明
《axi4_stream_qspi3_st77916》 
 
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/343c99c6-6ef4-47a9-a109-e1c2717aaab1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/eafd9eae-5b07-4e41-ab0a-5286892b82e2)

#