# AXI 1G/2.5G Ethernet Subsystem这个IP需要申请授权。
有网友分享了我一个破解版的（放在仓库里）。另外也可以到Xilinx官方去申请，我注册了一个账号，申请成功了一个试用版的 ，很容易申请。有License的IP打开后，左下角显示如下，注意关键词"Bought"。

<img width="690" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/bbd1cb33-5527-4866-8d4e-c0874d143733">


# 系统框图和信号流
<img width="950" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/71cfd726-6e11-43c0-8b9b-12dcb9b82eea">
<img width="842" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6b2f0ebe-fe2c-4ac4-a9ec-407ad7857440">

# 例程运行结果
1. 需要9.2k LUT6, 占了zynq7010大约50%资源。需要2个MMCM，用完了zynq的资源。
2. sdk直接使用demo例程即可运行，不需要做任何修改，这个与ps_lwip不同。例如lwip echo server或lwip tcp server perf。
3. 与电脑网卡连不上，原因不详（后来原因找到了，请往下看）。
4. 可以与路由器连，如果是自动协商，结果是100Mbps连接。

<img width="422" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/dd9c3e76-0079-48ef-b7ac-41a194c820bb">

5. 与路由器连，如果手动设定为固定1000Mbps，并且关闭dhcp，连不上。如果将速度降低为100Mbps，可以连上。
6. 与电脑连，如果手动设定为固定100Mbps，并且关闭dhcp，也可以连上。
7. 以上说明了一个问题：当发现连不上时，优先需要考虑的手段是，关闭dhcp，并且将速度降低。

<img width="782" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ee16e035-1e28-4376-b825-4957dc4a28b3">

上图是手动设置为100Mbps后，与电脑连的情况，可以正确连接。

8. 网友可以固定为1000Mbps测试通过，我的不行。可能跟网线也有关系。