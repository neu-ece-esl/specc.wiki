This wiki site records information on how to edit and debug SpecC code. Please feel free to update and expand the information if you have found a more efficient way. Sharing your thoughts will help all students.

# Basic Setup

## Accessing SpecC/SCE at Northeastern

The SpecC compilers and the SCE toolchain are installed on the Linux machines in the Engineering Computing Center of the College of Engineering (room 274 SNELL). The lab is open, and you can work on these machines locally (use your COE account). Alternatively, you can use the tools remotely as described in [RemoteAccess](https://nuforge.coe.neu.edu/gf/project/support/wiki/?pagename=RemoteAccess).

## First Steps

The following [<u>Intro</u>](/gf/project/specc/wiki/?pagename=Intro) describes basic usage of the SpecC compiler and guides through an Hello World example.

The SCE toolchain uses the SpecC compiler and implements a top-down design methodology. Follow the [<u>sceIntro</u>](/gf/project/specc/wiki/?pagename=sceIntro) for starting with SCE.

## Code Development Environments

As any language, SpecC could be written in any text editor such as vi or notepad. However, this bare metal editing can be cumbersome if it comes to compiling the code and hunting for bugs. The following list discusses how to expand commonly used editors/[IDEs](http://en.wikipedia.org/wiki/Integrated_development_environment "Wikipedia IDE") for use with [SpecC](http://en.wikipedia.org/wiki/SpecC "SpecC").

*   <span style="color: rgb(0, 51, 102);" class="Apple-style-span">[<u>Emacs</u>](/gf/project/specc/wiki/?pagename=Emacs)</span>
*   [<u>Eclipse</u>](/gf/project/specc/wiki/?pagename=Eclipse)
*   [<u>Notepad++</u>](/gf/project/specc/wiki/?pagename=Notepad%2B%2B)

## <span style="font-size: 12px; font-weight: normal;" class="Apple-style-span"><span style="font-size: 20px; font-weight: bold;" class="Apple-style-span">Debugging and Tracing</span></span>

Any SpecC design can be debugged identical to any c++ code using a debugger like [gdb](http://www.gnu.org/software/gdb/) or any of its variants integrated into your favorite IDE. For some basic guidance in how to approach the debugging, please check the following pages.

*   [<u>Basic Debugging with SpecC</u>](/gf/project/specc/wiki/?pagename=Basic+Debugging+with+SpecC)
*   [<u>SpecC SLDL-specific Debugging Aids</u>](/gf/project/specc/wiki/?pagename=SpecC+SLDL-specific+Debugging+Aids)
*   [<u>Debugging with DDD</u>](/gf/project/specc/wiki/?pagename=Debugging+with+DDD)
*   [<u>Signal Tracing with SpecC</u>](/gf/project/specc/wiki/?pagename=Signal+Tracing+with+SpecC)
*   [<u>Debugging generated code on ISS</u>](/gf/project/specc/wiki/?pagename=targetDebug)

Happy debugging!

# Manuals and Tutorials

## SpecC Language

*   Tutorial <span style="line-height: 18px;" class="Apple-style-span">SpecC SLDL and the design methodology </span><span style="line-height: 18px;" class="Apple-style-span"> [part 1](http://www.cecs.uci.edu/%7Edoemer/publications/ESC_02_1.pdf ),  [part 2](http://www.cecs.uci.edu/%7Ecad/publications/conferences/2000-04/esc02.349.pdf ) </span>
*   <span style="line-height: 18px;" class="Apple-style-span"><span style="line-height: normal;" class="Apple-style-span">SpecC  Language Reference Manual (LRM) [pdf](https://nuforge.coe.neu.edu/gf/download/wikifiles/24/571/SpecC_LRM_20_wBm.pdf)</span></span>
*   [<u>SpecC Standard Channel Library</u>](/gf/project/specc/wiki/?pagename=SpecC+Standard+Channel+Library)

## <span style="line-height: 18px;" class="Apple-style-span">System-on-Chip Environment (SCE)</span>

*   <span style="line-height: 18px;" class="Apple-style-span">System-on-Chip Environment (SCE) implements design methodology [Overview Article](http://www.hindawi.com/getarticle.aspx?doi=10.1155/2008/647953). </span>
*   SCE Manual [link](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/)
*   SCE Tutorial [html](http://www.ece.neu.edu/~specc/sce/sce-tutorial/html/), [pdf](http://www.ece.neu.edu/~specc/sce/sce-tutorial/sce-tutorial.pdf), (original [link](http://users.ece.utexas.edu/~gerstl/publications/TR-03-41.tutorial.pdf), Tutorial errata [link](http://class.ee.iastate.edu/cpre588/documents/other/sce-tutorial-errata.pdf))
*   Integrated processors with Instruction Set Simulators [<u>processors</u>](/gf/project/specc/wiki/?pagename=processors)
*   Automatically execute refinement through Makefiles or the GUI tester application [<u>refinementAutomation</u>](/gf/project/specc/wiki/?pagename=refinementAutomation)
*   Creating an own database module [<u>SCEDB</u>](/gf/project/specc/wiki/?pagename=SCEDB)

## [<u>SpecC FAQ</u>](/gf/project/specc/wiki/?pagename=SpecC+FAQ)

## **Development Information**

*   GUI Tester API [link](http://www.ece.neu.edu/~specc/sce/scetester.html)
*   Repository Layout and Rules [<u>repoRules</u>](/gf/project/specc/wiki/?pagename=repoRules)
*   Additional software available [<u>addlSw</u>](/gf/project/specc/wiki/?pagename=addlSw)
*   Refinement process details [<u>sceRefinements</u>](/gf/project/specc/wiki/?pagename=sceRefinements)
*   Using SCE - Latest on COE machines [<u>sceLatestCOE</u>](/gf/project/specc/wiki/?pagename=sceLatestCOE)
*   Developing SIR-based tools [<u>sirBasedDev</u>](/gf/project/specc/wiki/?pagename=sirBasedDev)

# Miscellaneous Topics

*   [<u>creating a new virtual machine</u>](/gf/project/specc/wiki/?pagename=creating+a+new+virtual+machine)
*   [Shapes template](https://nuforge.coe.neu.edu/gf/download/wikifiles/24/573/SpecC.v1.1.vss) for Visio 2007 provide the basic object for SpecC pictures. Thanks to Scott Weiner (F09). If you have suggestions and extensions, please let me know -- they will help other students.
*   Subversion SVN notes [<u>subversion</u>](/gf/project/specc/wiki/?pagename=subversion)