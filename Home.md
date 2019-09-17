This wiki site records information on how to edit and debug SpecC code. Please feel free to update and expand the information if you have found a more efficient way. Sharing your thoughts will help all students.

# Basic Setup

## Accessing SpecC/SCE at Northeastern

The SpecC compilers and the SCE toolchain are installed on the Linux machines in the Engineering Computing Center of the College of Engineering (room 274 SNELL). The lab is open, and you can work on these machines locally (use your COE account). Alternatively, you can use the tools remotely as described in [RemoteAccess](https://nuforge.coe.neu.edu/gf/project/support/wiki/?pagename=RemoteAccess).

## First Steps

The following [[Intro]] describes basic usage of the SpecC compiler and guides through an Hello World example.

The SCE toolchain uses the SpecC compiler and implements a top-down design methodology. Follow the [[sceIntro]] for starting with SCE.

## Code Development Environments

As any language, SpecC could be written in any text editor such as vi or notepad. However, this bare metal editing can be cumbersome if it comes to compiling the code and hunting for bugs. The following list discusses how to expand commonly used editors/[IDEs](http://en.wikipedia.org/wiki/Integrated_development_environment "Wikipedia IDE") for use with [SpecC](http://en.wikipedia.org/wiki/SpecC "SpecC").

*   [[Emacs]]
*   [Notepad++](https://github.com/neu-ece-esl/specc/wiki/Notepad-Plus-Plus)

## Debugging and Tracing 

Any SpecC design can be debugged identical to any c++ code using a debugger like [gdb](http://www.gnu.org/software/gdb/) or any of its variants integrated into your favorite IDE. For some basic guidance in how to approach the debugging, please check the following pages.

*   [[Basic Debugging]]
*   [[SLDL-specific Debugging Aids]]
*   [[Debugging with DDD]]
*   [[Signal Tracing with SpecC]]
*   [[Debugging generated code on ISS]]

Happy debugging!

# Manuals and Tutorials

## SpecC Language

*   Tutorial SpecC SLDL and the design methodology [part 1](http://www.cecs.uci.edu/%7Edoemer/publications/ESC_02_1.pdf ),  [part 2](http://www.cecs.uci.edu/%7Ecad/publications/conferences/2000-04/esc02.349.pdf ) 
*   SpecC  Language Reference Manual (LRM) [pdf](https://nuforge.coe.neu.edu/gf/download/wikifiles/24/571/SpecC_LRM_20_wBm.pdf)
*   [[Standard Channel Library]]

## System-on-Chip Environment (SCE)

*   System-on-Chip Environment (SCE) implements design methodology [Overview Article](http://www.hindawi.com/getarticle.aspx?doi=10.1155/2008/647953)
*   SCE Manual [link](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/)
*   SCE Tutorial [html](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/), [pdf](http://www.ece.neu.edu/~specc/sce/sce-tutorial/sce-tutorial.pdf), (original [link](http://users.ece.utexas.edu/~gerstl/publications/TR-03-41.tutorial.pdf), Tutorial errata [link](http://class.ee.iastate.edu/cpre588/documents/other/sce-tutorial-errata.pdf))
*   Integrated processors with Instruction Set Simulators [[processors]]
*   Automatically execute refinement through Makefiles or the GUI tester application [[refinementAutomation]]
*   Creating an own database module [[SCEDB]]

## [[SpecC FAQ]]

## **Development Information**

*   GUI Tester API [link](http://www.ece.neu.edu/~specc/sce/scetester.html)
*   Repository Layout and Rules [[repoRules]]
*   Additional software available [[addlSw]]
*   Refinement process details [[sceRefinements]]
*   Using SCE - Latest on COE machines [[sceLatestCOE]]
*   Developing SIR-based tools [[sirBasedDev]]

# Miscellaneous Topics

*   [Shapes template](https://nuforge.coe.neu.edu/gf/download/wikifiles/24/573/SpecC.v1.1.vss) for Visio 2007 provide the basic object for SpecC pictures. Thanks to Scott Weiner (F09). If you have suggestions and extensions, please let me know -- they will help other students.
