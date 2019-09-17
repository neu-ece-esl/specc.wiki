This wiki site records information on how to edit and debug SpecC code. Please feel free to update and expand the information if you have found a more efficient way. Sharing your thoughts will help all students.

# Basic Setup

## Accessing SpecC/SCE at Northeastern

The SpecC compilers and the SCE toolchain are installed on the Linux machines in the Engineering Computing Center of the College of Engineering. You can get a Linux remote desktop session using the [COE VLAB](http://help.coe.neu.edu/coehelp/index.php/VLAB). Use the *Linux_lab* cluster. The desktop session is helpful when using graphical output. All off-campus access (VLAB and ssh) requires using [Northeatern VPN](https://vpn.northeastern.edu).

Alternatively, you can use these machines remotely through ssh (replace <UserName> with your user name): 

~~~
ssh -X <UserName>@gateway.coe.neu.edu
~~~

In case you do not have an ssh client on your Windows machine (MAC and Linux have them anyway), try [putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

For future uses, you will also need an X server running on your machine in order to display graphical output on your local Windows machine (MAC and Linux are covered automatically). If  you do not have an X server installed, try [VcXsrv](https://sourceforge.net/projects/vcxsrv/). You can also use [MobaXterm](https://mobaxterm.mobatek.net/) which combines SSH terminal, file transfer and an XServer.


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
*   SpecC  Language Reference Manual (LRM) [pdf](https://github.com/neu-ece-esl/specc/raw/master/doc/SpecC_LRM_20_wBm.pdf)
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
*   [[Developing Tools using SIR]]

# Miscellaneous Topics

*   [Shapes template](https://github.com/neu-ece-esl/specc/raw/master/doc/SpecC.v1.1.vss) for Visio 2007 provide the basic object for SpecC pictures. Thanks to Scott Weiner (F09). If you have suggestions and extensions, please let me know -- they will help other students.
