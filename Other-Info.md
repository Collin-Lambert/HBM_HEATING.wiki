## Traffic Generator IP
![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/TG_IP.png)

### INPUTS
- axi_aclk 
  - from clock wizard 
  - clock for the axi interface and internal IP logic
- csr_start 
  - from UART / Control IP 
  - start signal
- read_or_write 
  - from UART / Control IP 
  - signal for which type of operation to perform [read, write, queued read, queued_write]
- address_inc_csr 
  - from UART / Control IP 
  - signal to enable or disable address incrementing
- port_mask 
  - from UART / Control IP 
  - signal that determines if assigned axi port should be enabled
- transaction_length 
  - from UART / Control IP 
  - signal for axi_len
- axi_arestn
- transaction_counter_ena 
  - from UART / Control IP 
  - enables transaction counting

### OUTPUTS
- axi 
  - to HBM controller
- transaction_inc_out 
  - to UART / Control IP 
  - transaction count inc signal

## UART / Control Logic IP
![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/TX_RX_IP.png)

### INPUTS
- clk
  - from board clock
- USB_UART_RX
- transaction_trigger_0 - 31 
  - from traffic generators
  - input for each of the 32 transaction_counter_ena signals
  - transaction counter increments on posedge of transaction_trigger
- clk_locked 
  - from clock wizard 
  - clock signal is stable
- transaction_complete 
  - from axi_lite_master 
  - signifies that the axi transaction completed

### OUTPUTS
- USB_UART_TX
- read_write 
  - to traffic generator
- address_inc 
  - to traffic generator
- start 
  - to traffic generator
- port_mask 
  - to traffic generator
- length 
  - to traffic generator
- transaction_counter_ena 
  - to traffic generator
- transact 
  - to axi lite master 
  - tell the axi master to begin a transaction
- clk_addr 
  - to axi lite master 
  - specifies which register to write to in the clock wizard
- clk_data 
  - to axi lite master 
  - specifies the data to write to the register in the clock wizard

## AXI-LITE Master IP
![](https://github.com/Collin-Lambert/HBM_HEATING/blob/main/IMAGES/AXI_LITE_IP.png)

### INPUTS
- axi_aclk
  - from board clock
  - clock for the axi interface and internal IP logic
- transact
  - from UART / Control IP
  - signals IP to start an axi transaction
- read_or_write
  - from constant
  - held high to only allow writes
- addr
  - from UART / Control IP
  - address to write to
- write_data
  - from UART / Control IP
  - data to write
- axi_aresetn

### OUTPUTS
- axi
  - to clock wizard
- read_data
  - not connected
- transaction_complete
  - to UART / Control IP
  - signifies that axi transaction completed

## Dynamic Re-clocking
The Xilinx Clocking Wizard IP provides the option to enable dynamic clock reconfiguration. This enables an AXI 4 lite port that is used for reconfiguration. 

For this project I chose to do the reconfiguration by enabling the "Write DRP registers" option. This allows the axi port to directly write to the configuration registers.

I discovered that I can stably run the HBM chips at 650 MHz but still wanted to option to clock the chips at their officially supported clock rates. Thus, dynamic re-clocking. 

The AXI_LITE_MASTER IP is designed specifically for this purpose

I have clock options for 
- 650 MHz axi, 144.44 MHz hbm_ref [overclocked]
- 450 Mhz axi, 100.00 MHz hbm_ref [official maximum]
- 325 Mhz axi, &nbsp; 72.22 MHz hbm_ref [underclocked]