# Signal Tracing with SpecC

It's becoming annoying when I tried to debug my SPECC code with multiple threads executing concurrently, especially, when some of them call the same global function.  It's becoming extremely helpful to know what is the code current state.

I'd like to quote one example from the technical report to explain how to use debugging and tracing tools for SPECC code.

Printing Structural Hierarchy for Debugging

The following example shows how a designer can make use of the print_active_path debug function to help trace the path of a design's execution. This examples is made up of two behaviors, a sender and a receiver, running in parallel and communicating through the use of a channel. By inserting a few lines of debug code in the channel's send_word and receive_word functions, the designer can see which behavior is calling the channel methods and at what time.  

~~~ Java 
behavior Main {
  C  c;/* using channel c*/
  R  r(c);/* connect a receiver r*/
  S  s(c);/* with a sender s*/  
  int main(void)  
  {
    sim_time_string  buf;
    printf("Time =%5sns: Main::main(): Starting S and R in  
           parallel...\n", time2str(buf, now()));
    par {
       s.main();/* sender and receiver run in parallel */
       r.main();  
    }
    printf("Time =%5sns: Main::main(): Exiting...\n",
    time2str(buf, now()));  
    return(0);  
  }  
};
~~~

The above code sneppit shows the main method for the example design. As we can see, the Main behavior contains two child behaviors, r and s, and a single channel, c, that is used for communication. Main starts r and s running in parallel.  

~~~ Java 
void send_word(int Word)/* internal sender routine */  
{  
#ifdef DEBUG  
 // find out which instance of the C channel is being called const int MAX_LEN = 128;
  fprintf(stderr, "Time: ");
  print_now();
  fprintf(stderr, " ");
  fprintf(stderr, "in C::send_word\n");
  fprintf(stderr, "The active behavior is: ");
  print_active_path(MAX_LEN);
  fprintf(stderr, "The current channel is: ");
  print_current_path(MAX_LEN);  
#endif  
 while(ValidWire)  
  {
    wait SyncWire;  
  }
  DataWire = Word;
  ValidWire = true;
  waitfor SEND_CYCLE;
  notify(SyncWire);  
}
~~~

The above code shows how the designer could insert debug calls into the channel's send_word method. All of the debug code is wrapped in the conditional compile section that begins with #ifdef DEBUG. Here, we make use of a combination of the print_now, print_active_path, and print_current_path debug functions. Similar debug code is also added to the receive_word channel  
method.

With this debug code added, the designer can rapidly verify that the basic operations are working correctly. That is, that behavior s is acting as the sender and that behavior r is acting as the receiver, with channel c serving as the communication channel. The following shows an excerpt of the output of the design running with debugging enabled. As we can see, Main.s calls Main.c.send_word on a regular basis -- every 10 ps -- and Main.r calls Main.c.receive_word also on a regular basis. The design appears to be functioning correctly.

~~~
Time: 2270 in C::send_word The active behavior is: Main.s The current channel is: Main.c  
Time: 2270 in C::receive_word The active behavior is: Main.r The current channel is: Main.c  
Time: 2280 in C::send_word The active behavior is: Main.s The current channel is: Main.c  
Time: 2280 in C::receive_word The active behavior is: Main.r The current channel is: Main.c  
Time: 2290 in C::send_word The active behavior is: Main.s The current channel is: Main.c  
Time: 2290 in C::receive_word The active behavior is: Main.r The current channel is: Main.c  
Time: 2300 in C::send_word The active behavior is: Main.s The current channel is: Main.c  
Time: 2300 in C::receive_word The active behavior is: Main.r The current channel is: Main.c  
Time: 2310 in C::send_word The active behavior is: Main.s The current channel is: Main.c  
Time: 2310 in C::receive_word The active behavior is: Main.r The current channel is: Main.c ~~~
~~~

## Recording and Displaying Signal Waveforms

There is a another way to trace every signal defined in the behaviors of your design. By adding **'-G', '-Tvcd'** in the scc compiler option, after compiling and running the simulation, the execution will produce a '.vcd' file which is a simulation log file. This file records of simulation time changes as well as changes of values of variables in the system. Using GTKWave, which is free waveform viewer, it can parse this simulation log and create a graph of the variables values as a function of time. Following is a screen shot of the waveform from **'.vcd'** file. The given example is a simulation result for a 3x3 network on chip mesh. This graph shows a packet transmission from Router 4 to Router 2, which pass through Router 5\. The packet length is 10\. In this figure, designer can follow exactly the packet transmission from this GUI and it's easier to detect the bug if there is any.

~~~ sh
scc Design -sc2out -g -G -Tvcd
./Design
gtkwave Design.vcd  
~~~

You may also check [Efficient Debugging and Tracing of System Level Designs](http://www.cecs.uci.edu/technical_report/TR06-08.pdf) for detailed implementation