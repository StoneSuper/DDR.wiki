## 常用参数说明：( https://medium.com/@mitali.soni04 )

**tRCD**: Delay in moving data from DRAM cells to sense amplifiers as a part of row activation command (referred to as activate command)

**tRAS**: The minimum time from the initial issuance of the row access command, till the DRAM cells are ready for a precharge

> For reads, tRAS ≥ tRCD+ tCAS +Max( tCCD, data burst duration)

> In case of writes, tRAS ≥ tRCD + tCWD +tCCD + tWR

**tCAS**: Time between column read command and valid data on the data bus. Modern DRAM move data in short and continuous bursts.

**tCCD**: Number of cycles that must be allowed to elapse between successive column commands, determined by internal burst length of the DRAM device.

**tCWD**: Delay between issuance of the column-write command and placement of data on the data bus by the memory controller

**tWR**: The minimum time between the end of a write data burst and the start of a precharge command

**tWTR**: The minimum time interval between the end of a write data burst and the start of a column-read command. Time taken by the write command to release I/O gating resources.

**tRP**: Delay to reset the bitlines and the sense amplifiers

**tRC**: The time interval between accesses to different rows within a same bank

> tRC = tRAS + tRP

**tRRD**: Minimum delay between row activation commands to different banks within a same DRAM device

**tRFC**: Time between a refresh command and a successive refresh or activate

**tFAW**: Rolling time window in which maximum of four banks can be activated

**tRTRS**: Rank to rank switching penalty due to system level data strobe resynchronization
