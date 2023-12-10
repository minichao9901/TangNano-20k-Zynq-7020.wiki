## 1）如何给自己设计的ip自动生成例化模板？
https://blog.csdn.net/qq_34895681/article/details/129889977
* 首先，把要生成例化模板的HDL文件设置为top文件，并点击Open Elaborated Design
* 然后，在Tcl Console中执行指令
```tcl
xilinx::designutils::write_template -template -verilog
```
* 然后到这个路径下去取  
<img width="537" alt="image" src="https://github.com/minichao9901/fpga_verilog/assets/61445559/85119562-501f-456a-86d0-152c3fd3d071">

## 2）在代码写完后，在综合之前，先做一个RTL Analysis。
如果代码有错误，或者引脚分配冲突，都会报错来。这个速度很快。  
这个模式也可以分配引脚。
<img width="971" alt="image" src="https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8856c073-93ee-4a6a-9067-4f5525185149">
