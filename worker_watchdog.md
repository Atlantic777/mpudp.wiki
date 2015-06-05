This watchdog should monitor both the TX buffer and worker available worker threads. If there is data to send, and there is any available workers, push data to their tmp buffers and remove data from the main tx buffer. 

Block if there is no data in the main TX buffer and if there is no available workers.