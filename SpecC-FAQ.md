# 1. My architecture model does not show any timing information, why?

SpecC/SCE can incorporate retargetable performance estimation. In result, the generated model shows a simulated time (virtual time) progress as if executed on the selected processing element (to some degree). For this a profiling and estimation approach is used. To get  timing, make sure to:

1.  Ensure that instrumentation is enabled ([link](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/simanal.html#AEN392)). Validate that there is a check mark at  
    Validation -> Enable Instrumentation
2.  Compile the instrumented code  
    Validation -> Compile
3.  Simulate the instrumented code  
    Validation -> Simulate  
    Now, your directory should contain files named *bb_counter.prf, *fn_counter.prf
4.  Profile ([link](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/simanal.html#PROFS)) the application to get the raw (non-targeted) computation demand  
    Validation -> Profile  
    In result, your design window will show on the right half the raw compuation demand (e.g. number of operations) for the currently selected design element.
5.  Analyze ([link](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/simanal.html#ANALP)) the application to tstimate the Processing Element specific metrics (including delays)  
    Validation -> Estimate  
    In result, the design window now shows the targeted estimated performance metrics for each selected PE. \

Finally, when executing the architecture refinement, ensure that "Insert Avg. Delays" is selected.

# 2. What is the difference between "analyze" and "evaluate"?

Analyze shows computational complexity for the whole design. Dynamic assumes the whole design is on one PE.

Evaluate, conversely, takes mapping into account. It observes the behavioral hierarchy compound computation at top level. It observes PE-specific mappings. 

# 3. What is a unit of time? How can I define a specified timing delay?

Each discrete even simulation system defines can define an own meaning for the simulation time unit. It is only a matter of having a consistent database. Currently, SpecC and the SCE database assume that a single unit of time (waitfor 1) is equivalent to 1ps. To make your code independent of these definitions, use commonly defined constants: _PICO_SEC_, _NANO_SEC,_ _MICRO_SEC_, _MILLI_SEC_, and _SEC_. These definitions are made in _sim.sh_. The following example illustrates how to wait for 100ms:

~~~
#include <sim.sh>
/* ... */
waitfor(100 MILLI_SEC);
~~~

# 4\. Compilation Error: Expression not constant

Example when error happens:

~~~
void myFunc() {
  int *pFoo = &global;
}
~~~

This is one restriction the SpecC compiler has. When a pointer variable is initialized at time of declaration, the value needs to be constant. This restriction has to do with the internal compiler organization, as it otherwise needs information from a later stage (such as linking). Luckily the solution is straight forward: separate variable declaration and initialization into two separate lines:

~~~
void myFunc() {
  int *pFoo;
  pFoo = &global;
}
~~~

# 5\. Which Database does SCE Chose?

SCE stores the configuration in a .scerc directory. It searches by default:

File ~/.sce/scerc

Under some condition also in ~/.qt/scerc

Then $SPECC/...

To alter the search path use SCERC_PATH environment variable.