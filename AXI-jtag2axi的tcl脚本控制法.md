# D1 可以在vivado中烧录bitstream，然后用tcl脚本来读写寄存器
jtag2axi_cmd.tcl脚本如下
```tcl
# An highlighted block
proc ReadReg { Addr } {
puts "Start reading operation"
set address [format "0x%08X" $Addr]
set len 1
create_hw_axi_txn read_txn -force [get_hw_axis hw_axi_1] -type read \
-address $address -len $len
run_hw_axi [get_hw_axi_txns read_txn]
set read_proc [list [report_hw_axi_txn [get_hw_axi_txns read_txn]]];
set read_status_value [lindex $read_proc 0 1]
delete_hw_axi_txn [get_hw_axi_txns read_txn]
return $read_status_value;
}

proc WriteReg { Addr data} {
set len 1
set address [format "0x%08X" $Addr]
set data [format "0x%08X" $data]
create_hw_axi_txn -force write_txn [get_hw_axis hw_axi_1] -type write \
-address $address -len $len -data $data
run_hw_axi [get_hw_axi_txns write_txn]
delete_hw_axi_txn [get_hw_axi_txns write_txn]
}
```

# D2 仍然以jtag2axi控制cdma为例来说明
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/5f526e8e-787a-4d50-b8c8-e85243bd6027)

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/285b9198-7a72-4583-b435-8e8b99b4d250)

读写bram

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/83c37a29-56c5-41b6-a756-e5b29833ffe3)

控制led灯

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/91842590-e632-4b19-8a72-dfc937e60d08)

读取sw状态

# 待完成
tcl脚本是非常强大的。可以补充busrt_write, burst_read等内容。burst_write可以实现写入的序列是0,1,2,...自动递增的。这个是脚本容易实现的。