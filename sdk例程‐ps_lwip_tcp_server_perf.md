# zynq的网口虽然与主机的网卡相连，但是2个网口的ip地址和端口号是各自的，并不相同
例如下图用perf测试网络速度。可以看出，zynq的ip是192.168.0.10，端口是5001。主机网口的ip是192.168.0.11，端口是60285  
网络速度大约600Mbps

<img width="827" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/586f5ec7-6693-4728-9ff5-67daea50c9e7">
