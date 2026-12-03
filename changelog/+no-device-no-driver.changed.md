A process whose `CUDA_VISIBLE_DEVICES` is set and empty no longer loads the CUDA driver at `wp.init()`: it runs on
the CPU alone without opening the driver's control device, which waits uninterruptibly while another process holds
the driver's lock.
