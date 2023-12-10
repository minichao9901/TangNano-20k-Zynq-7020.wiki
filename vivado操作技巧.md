## 1）如何给自己设计的ip自动生成例化模板？
https://blog.csdn.net/qq_34895681/article/details/129889977
* 首先，把要生成例化模板的HDL文件设置为top文件，并点击Open Elaborated Design
* 然后，在Tcl Console中执行指令
```tcl
xilinx::designutils::write_template -template -verilog
```
* 然后到这个路径下去取  
<img width="537" alt="image" src="https://github.com/minichao9901/fpga_verilog/assets/61445559/85119562-501f-456a-86d0-152c3fd3d071">
