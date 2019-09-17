# System-on-Chip Environment, First Steps

The System-on-Chip Environment ([SCE](http://www.cecs.uci.edu/~cad/)) was developed by the CAD group at University of California Irvine. It implements a system-level top-down design methodology ([link](http://www.cecs.uci.edu/~cad/researchMain.html)) using the SpecC SLDL.

This page leads through the first steps of using the SCE environment.

## Prerequisites

*   Local or remote working on a machine with SCE installed ([link](https://nuforge.coe.neu.edu/gf/project/support/wiki/?pagename=RemoteAccess)). Ensure that graphical output is enabled ([link](https://nuforge.coe.neu.edu/gf/project/support/wiki/?&pageid=242#remoteX11))
*   Environment setup for SpecC/SCE usage, **needed on every login**. See Setting Up Environment [link](https://nuforge.coe.neu.edu/gf/project/specc/wiki/?&pageid=158)

Once the setup file is sourced you are ready to run the SpecC reference compiler ‘scc’ at your command line. You can get help on the command line options of the SpecC compiler and any of the ‘sir_xxx’ tools by using ‘man <_command_>’. The installation directory of the SpecC tool set can be accessed using the environment variable ‘$SPECC’.

As part of the tool access, you now can start the System-on-Chip Environment (SCE) simply by typing: ```sce```

This will open the SCE window. You can get online help at any time through the help buttons (e.g. during dialogs), or by selecting (Help→Manual). Additional documentation is available within the sce installation and online:

- SCE Manual [html](http://www.ece.neu.edu/~specc/sce/sce-manual/), ```$SPECC/doc/SCE_Manual```
- SCE Specification Reference Manual ```$SPECC/doc/SpecRM.pdf```
- SCE Database Reference Manual ```$SPECC/doc/DBRM.pdf```
- SpecC Language Reference Manual SpecC_LRM_20_wBm.pdf, ```$SPECC/doc/SpecC_LRM.pdf```

# SCE Tutorial

The SCE tutorial ([html](http://indigo.ece.neu.edu/%7Especc/sce/sce-tutorial/html/), [pdf](http://indigo.ece.neu.edu/%7Especc/sce/sce-tutorial/sce-tutorial.pdf)) guides you through the SCE environment by use an example design. Throughout the tutorial you will design a GSM Voice Transcoder (Vocoder) application for mobile cellphone application. Follow the instructions below to get started with the tutorial.

1.  Setup the environment ([link](https://nuforge.coe.neu.edu/gf/project/support/wiki/?pagename=RemoteAccess))
2.  The tutorial needs about 200MB of disk space for completion. Please ensure that you have sufficient space in your home directory before starting.
3.  Create the demo setup:

~~~
mkdir demo 
> cd demo 
> setup_demo.{c}sh
~~~

Note that setup_demo has printed as a side effect a command. This command was internally executed to setup the environment. Please note down this command (you will need it for restarting work on the tutorial).

6.  Start following the description of the tutorial [html](http://indigo.ece.neu.edu/%7Especc/sce/sce-tutorial/html/), [pdf](http://indigo.ece.neu.edu/%7Especc/sce/sce-tutorial/sce-tutorial.pdf)
    *   Note that this tutorial is an updated version of the original from 2003 [link](http://users.ece.utexas.edu/%7Egerstl/publications/TR-03-41.tutorial.pdf), and its errata (thanks to Andreas Gerstlauer), that captured all the developments since then [errata](http://class.ee.iastate.edu/cpre588/documents/other/sce-tutorial-errata.pdf).
7.  You can quit the tutorial at some intermediate step. To continue your work you need to setup the environment again (source …). In addition you need to run the specific command for the environment of this demo. This was the command setup_demo has printed in step 4\. In case you forgot that particular command, you can call setup_demo again (make sure in the same directory). You will then, however, have to live with some error messages (which you can ignore).

You can continue the tutorial by launching SCE, opening the vocoder.sce project and then loading the last generated sir file by double-clicking on it in the project window.

Enjoy the explorations in the design space!