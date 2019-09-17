# SpecC SLDL-specific Debugging Aids

SpecC offers some tools to aid the multi-threaded debugging. These capabilities are build in to the compiled executable, just make sure to compile with '-G' flag as described above.  My favorites are the following. 

Print current virtual time: 

~~~
(gdb) p now()
$1 = 10
~~~

This shows that the current virtual time is 10\. Similarly, the simulator can state the current delta cycle (remember the delta cycle increases with event propagation):

~~~
(gdb) p delta()
$2 = 0
~~~

A complete view of the simulator state is also available: 

~~~
(gdb) p _print_simulator_state()
time: 10:0
Active Behavior Instance Current Instance         State Method
Main.dut.b23.b3          Main.dut.b23.b3          Run   main
Main.dut.b23.b2          Main.dut.b23.b2          Sleep main
~~~

The printed simulator state above indicates two behaviors (b2 and b3) are currently active. Behavior b3 is running in the method main(), while behavior b2 is currently sleeping (i.e. waiting in a waitfor() call). 

These few methods only outline a tiny set of the debugging aids within SpecC. To learn about more debugging facilities, please check the excellent report: [Efficient Debugging and Tracing of System Level Designs](http://www.cecs.uci.edu/technical_report/TR06-08.pdf). 