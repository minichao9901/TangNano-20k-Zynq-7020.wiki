```verilog
module uiFDMA#
(
    parameter  integer M_AXI_ID_WIDTH   = 1,
    parameter  integer M_AXI_ID         = 0,
    parameter  integer M_AXI_ADDR_WIDTH = 32,
    parameter  integer M_AXI_DATA_WIDTH = 128
)
(
    input  wire [M_AXI_ADDR_WIDTH-1 : 0] fdma_waddr,
    input                                fdma_wareq,
    input  wire [15 : 0]                 fdma_wsize,
    output reg                           fdma_wbusy,

    input  wire [M_AXI_DATA_WIDTH-1 :0]  fdma_wdata,
    output reg                           fdma_wvalid,
    input  wire                          fdma_wready,

    input  wire [M_AXI_ADDR_WIDTH-1 : 0] fdma_raddr,
    input                                fdma_rareq,
    input  wire [15 : 0]                 fdma_rsize,
    output reg                           fdma_rbusy,

    output wire [M_AXI_DATA_WIDTH-1 :0]  fdma_rdata,
    output reg                           fdma_rvalid,
    input  wire                          fdma_rready,

    input  wire                          M_AXI_ACLK,
    input  wire                          M_AXI_ARESETN,

    output wire [M_AXI_ID_WIDTH-1 : 0]   M_AXI_AWID,
    output reg  [M_AXI_ADDR_WIDTH-1 : 0] M_AXI_AWADDR,
    output reg  [7 : 0]                  M_AXI_AWLEN,
    output wire [2 : 0]                  M_AXI_AWSIZE,
    output wire [1 : 0]                  M_AXI_AWBURST,
    output wire                          M_AXI_AWLOCK,
    output wire [3 : 0]                  M_AXI_AWCACHE,
    output wire [2 : 0]                  M_AXI_AWPROT,
    output wire [3 : 0]                  M_AXI_AWQOS,
    output reg                           M_AXI_AWVALID,
    input  wire                          M_AXI_AWREADY,

    output wire [M_AXI_ID_WIDTH-1 : 0]   M_AXI_WID,
    output reg  [M_AXI_DATA_WIDTH-1 : 0] M_AXI_WDATA,
    output wire [M_AXI_DATA_WIDTH/8-1 : 0] M_AXI_WSTRB,
    output reg                           M_AXI_WLAST,
    output reg                           M_AXI_WVALID,
    input  wire                          M_AXI_WREADY,
    input  wire [M_AXI_ID_WIDTH-1 : 0]   M_AXI_BID,
    input  wire [1 : 0]                  M_AXI_BRESP,
    input  wire                          M_AXI_BVALID,
    output wire                          M_AXI_BREADY,

    output wire [M_AXI_ID_WIDTH-1 : 0]   M_AXI_ARID,
    output reg  [M_AXI_ADDR_WIDTH-1 : 0] M_AXI_ARADDR,
    output reg  [7 : 0]                  M_AXI_ARLEN,
    output wire [2 : 0]                  M_AXI_ARSIZE,
    output wire [1 : 0]                  M_AXI_ARBURST,
    output wire                          M_AXI_ARLOCK,
    output wire [3 : 0]                  M_AXI_ARCACHE,
    output wire [2 : 0]                  M_AXI_ARPROT,
    output wire [3 : 0]                  M_AXI_ARQOS,
    output reg                           M_AXI_ARVALID,
    input  wire                          M_AXI_ARREADY,
    input  wire [M_AXI_ID_WIDTH-1 : 0]   M_AXI_RID,
    input  wire [M_AXI_DATA_WIDTH-1 : 0] M_AXI_RDATA,
    input  wire [1 : 0]                  M_AXI_RRESP,
    input  wire                          M_AXI_RLAST,
    input  wire                          M_AXI_RVALID,
    output reg                           M_AXI_RREADY
);

localparam AXI_BYTES = M_AXI_DATA_WIDTH / 8;

// Write state machine states
typedef enum logic [2:0] {
    W_IDLE,
    W_ADDR,
    W_DATA,
    W_RESP
} w_state_t;

w_state_t w_state = W_IDLE;

// Read state machine states
typedef enum logic [2:0] {
    R_IDLE,
    R_ADDR,
    R_DATA
} r_state_t;

r_state_t r_state = R_IDLE;

reg [15:0] wfdma_cnt = 0;
reg [15:0] rfdma_cnt = 0;

reg [8:0] wburst_len = 0;
reg [8:0] rburst_len = 0;

assign M_AXI_AWID = M_AXI_ID;
assign M_AXI_WID = M_AXI_ID;
assign M_AXI_AWLEN = wburst_len - 1;
assign M_AXI_AWSIZE = clogb2(AXI_BYTES - 1);
assign M_AXI_AWBURST = 2'b01;
assign M_AXI_AWLOCK = 1'b0;
assign M_AXI_AWCACHE = 4'b0010;
assign M_AXI_AWPROT = 3'h0;
assign M_AXI_AWQOS = 4'h0;
assign M_AXI_WSTRB = {(AXI_BYTES){1'b1}};
assign M_AXI_BREADY = 1'b1;

assign M_AXI_ARID = M_AXI_ID;
assign M_AXI_ARLEN = rburst_len - 1;
assign M_AXI_ARSIZE = clogb2(AXI_BYTES - 1);
assign M_AXI_ARBURST = 2'b01;
assign M_AXI_ARLOCK = 1'b0;
assign M_AXI_ARCACHE = 4'b0010;
assign M_AXI_ARPROT = 3'h0;
assign M_AXI_ARQOS = 4'h0;

assign fdma_rdata = M_AXI_RDATA;

function integer clogb2(input integer bit_depth);
    integer i;
    begin
        clogb2 = 0;
        for (i = 0; bit_depth > 0; i = i + 1)
            bit_depth = bit_depth >> 1;
        clogb2 = i;
    end
endfunction

// Write state machine
always @(posedge M_AXI_ACLK) begin
    if (!M_AXI_ARESETN) begin
        w_state <= W_IDLE;
        M_AXI_AWADDR <= 0;
        M_AXI_AWVALID <= 1'b0;
        M_AXI_WDATA <= 0;
        M_AXI_WVALID <= 1'b0;
        M_AXI_WLAST <= 1'b0;
        wfdma_cnt <= 0;
        fdma_wbusy <= 1'b0;
        fdma_wvalid <= 1'b0;
    end else begin
        case (w_state)
            W_IDLE: begin
                fdma_wbusy <= 1'b0;
                if (fdma_wareq) begin
                    M_AXI_AWADDR <= fdma_waddr;
                    wburst_len <= (fdma_wsize > 256) ? 256 : fdma_wsize[7:0];
                    w_state <= W_ADDR;
                end
            end
            W_ADDR: begin
                fdma_wbusy <= 1'b1;
                M_AXI_AWVALID <= 1'b1;
                if (M_AXI_AWREADY) begin
                    M_AXI_AWVALID <= 1'b0;
                    w_state <= W_DATA;
                end
            end
            W_DATA: begin
                M_AXI_WDATA <= fdma_wdata;
                M_AXI_WVALID <= 1'b1;
                M_AXI_WLAST <= (wfdma_cnt == (wburst_len - 1));
                fdma_wvalid <= M_AXI_WREADY;
                if (M_AXI_WREADY) begin
                    wfdma_cnt <= wfdma_cnt + 1;
                    if (M_AXI_WLAST) begin
                        w_state <= W_RESP;
                    end
                end
            end
            W_RESP: begin
                M_AXI_WVALID <= 1'b0;
                if (M_AXI_BVALID) begin
                    w_state <= W_IDLE;
                end
            end
        endcase
    end
end

// Read state machine
// Read state machine
always @(posedge M_AXI_ACLK) begin
    if (!M_AXI_ARESETN) begin
        r_state <= R_IDLE;
        M_AXI_ARADDR <= 0;
        M_AXI_ARVALID <= 1'b0;
        M_AXI_RREADY <= 1'b0;
        rfdma_cnt <= 0;
        fdma_rbusy <= 1'b0;
        fdma_rvalid <= 1'b0;
        rburst_len <= 0;
    end else begin
        case (r_state)
            R_IDLE: begin
                fdma_rbusy <= 1'b0;
                if (fdma_rareq) begin
                    M_AXI_ARADDR <= fdma_raddr;
                    rburst_len <= (fdma_rsize > 256) ? 256 : fdma_rsize[7:0];
                    M_AXI_ARLEN <= rburst_len - 1;  // 使用 rburst_len 设置 ARLEN 信号
                    r_state <= R_ADDR;
                end
            end
            R_ADDR: begin
                fdma_rbusy <= 1'b1;
                M_AXI_ARVALID <= 1'b1;
                if (M_AXI_ARREADY) begin
                    M_AXI_ARVALID <= 1'b0;
                    r_state <= R_DATA;
                end
            end
            R_DATA: begin
                M_AXI_RREADY <= 1'b1;
                if (M_AXI_RVALID) begin
                    fdma_rvalid <= 1'b1;
                    rfdma_cnt <= rfdma_cnt + 1;
                    if (M_AXI_RLAST) begin
                        r_state <= R_IDLE;
                    end
                end
            end
        endcase
    end
end
endmodule
```