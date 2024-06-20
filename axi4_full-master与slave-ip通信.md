# 目标
* 第一步：创建axi4 full master与slave ip，用master读写slave
* 第二步，在axi4 full master/slave中，用二维数组替换
* 第三步，用bram替换

# 第一步
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f91ef16-9fc0-478f-a530-d93d9872b79f)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/82f684e5-4949-4db2-8e10-d3e7aeff54d4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6b1d45ca-55d8-4a30-891d-9b4423b973dd)
以上是axi4 master的设置，默认启动读写4k bytes

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/03b67f5d-5f3b-493a-8963-0e9274ba41b8)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b63801cd-2919-4f9e-8443-707824224459)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1f5535ee-3a46-4b57-9896-f09bf949cf62)
以上是axi4 slave的修改，让其ram容量有4k bytes

# 仿真结果
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/f6eae58b-e2bc-41b1-a46c-534c74314788)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/6bf478bd-accd-4722-9b4d-faa431f6ad18)
写入1-1024，读出也是1-1024正确

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/89c9759d-7cb6-4855-a399-ee6e0521c7e6)
观察axi4_slave的内部波形，可见4块reg_mem都写入了数据。

# 第二步，在axi4 full master/slave中，用二维数组替换
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/4947a46d-0d5a-47a3-99e9-07a7ad3a541d)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/b7b2841c-f0e6-49da-94a7-f791228fc0c1)


先观察AXI4的几个关键信号。对于写，由于是burst模式，可见awvalid/awready只在开始发一次，后面就没有了，这与axi4-lite不同。因此awvalid/awready信号不能用来产生写信号。对于读也是这样，arvalid/arrready不能用于产生读信号。

![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ac1ffe4d-b629-4935-b1f8-9c931fe94152)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0bdf3c8c-e195-4581-981f-ea414212beb0)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7cd68f6c-a9fc-4aa2-8e1c-426d5a64c11a)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/7548e6a0-122a-46bf-86ce-c4127bf42f0e)

注意mem_wren, mem_rden信号的产生。

## 代码对比，看我们在原始axi4 full slave代码上做了什么修改
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8a68ae31-1d0b-4f29-950f-2f825b429ab4)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/14b7adcb-1711-4c28-b569-5f4afc01be9e)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3fe481ed-712c-459e-b593-1952db5ab23c)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c7c516fc-dadd-47d2-b91d-ea70b4e66ad0)

```verilog
parameter integer C_S_AXI_ADDR_WIDTH	= 12,
localparam integer OPT_MEM_ADDR_BITS = 9;

	// ------------------------------------------
	// -- Example code to access user logic memory region
	// ------------------------------------------
	reg [31:0] my_mem[0:1023];
	wire mem_rden;
	wire mem_wren;
	//wire [31:0] data_in ;
	//wire [31:0] data_out;
	
	assign mem_wren = axi_wready && S_AXI_WVALID ;
	assign mem_rden = axi_arv_arr_flag ; //& ~axi_rvalid
	assign mem_address = (axi_arv_arr_flag? axi_araddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB]:(axi_awv_awr_flag? axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB]:0));
	

	//assigning 32 bit data
	//assign data_in  = S_AXI_WDATA;
	//assign data_out = my_mem[mem_address];

	always @( posedge S_AXI_ACLK )
	begin
	  if (mem_wren && S_AXI_WSTRB==4'b1111)
	    begin
	      my_mem[mem_address] <= S_AXI_WDATA;
	    end   
	end    
	
	always @( posedge S_AXI_ACLK )
	begin
	  if (mem_rden)
	    begin
	      mem_data_out[0] <=my_mem[mem_address] ;
	    end   
	end    

	always @( mem_data_out, axi_rvalid)
	begin
	  if (axi_rvalid) 
	    begin
	      // Read address mux
	      axi_rdata <= mem_data_out[0];
	    end   
	  else
	    begin
	      axi_rdata <= 32'h00000000;
	    end       
	end    

	// Add user logic here

	// User logic ends
````

# 仿真波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/8d583bed-900d-4669-873f-cef2508b7a86)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/28f787b3-fd73-47cd-ade6-8549ae5dbf20)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/3d9ec92b-be24-4ba3-9e50-ac0c835f1430)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/78d1491a-6395-48fa-8467-bad03ca398db)

可以看到axi4 full slave ip中mem的写入是正常。axi4 full master的发送和接收数据是正确的。axi4 full master ip的结果比对是正确的。


![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/a4e3d47c-bca5-4644-814e-b725f9382339)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9ced2292-b6aa-463c-af36-1cb87977ede9)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/59202b50-4497-4e2c-9a6b-8e7eca169783)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/0c4368c8-69e5-4522-80bb-1d82c7758691)

我们在axi4 master中定义了一块mem来接收到的数据。可见波形也是正确的。

# 第三步：用bram替换
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/1314df18-6b7c-44a3-944a-12d1f84af8f1)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/9139a85e-f105-4553-b47a-0c0361c5d573)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/90b2960c-1902-4a35-ac34-6542914420c9)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/ebaa3dba-2fe5-41ac-9fb5-14db5544c3f0)

bram的设置是32x1024，single-port

```verilog
// ------------------------------------------
	// -- Example code to access user logic memory region
	// ------------------------------------------
	wire mem_rden;
	wire mem_wren;
	
	assign mem_wren = axi_wready && S_AXI_WVALID ;
	assign mem_rden = axi_arv_arr_flag ; //& ~axi_rvalid
	assign mem_address = (axi_arv_arr_flag? axi_araddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB]:(axi_awv_awr_flag? axi_awaddr[ADDR_LSB+OPT_MEM_ADDR_BITS:ADDR_LSB]:0));
	
	wire clka;
	wire [0 : 0] wea;
	wire [9 : 0] addra;
	wire [31 : 0] dina;
	wire [31 : 0] douta;

	assign clka=S_AXI_ACLK;
	assign wea=mem_wren;
	assign addra=mem_address;
	assign dina=S_AXI_WDATA;

		// Add user logic here
	blk_mem_gen_0 your_instance_name (
	  .clka(clka),    // input wire clka
	  .ena(1'b1),      // input wire ena
	  .wea(wea),      // input wire [0 : 0] wea
	  .addra(addra),  // input wire [9 : 0] addra
	  .dina(dina),    // input wire [31 : 0] dina
	  .douta(douta)  // output wire [31 : 0] douta
	);

	always @( douta, axi_rvalid)
	begin
	  if (axi_rvalid) 
	    begin
	      // Read address mux
	      axi_rdata = douta;
	    end   
	  else
	    begin
	      axi_rdata = 32'h00000000;
	    end       
	end    


	// User logic ends
```

## 仿真波形
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/29a17361-84a4-4583-b283-9ff14068d200)
![image](https://github.com/minichao9901/TangNano-20k-Zynq-7020/assets/61445559/c68a2ca1-69a3-481d-b737-a453ed131454)

可以看到结果正确