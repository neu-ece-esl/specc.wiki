## 1) Setting the Environment (EVERY LOGIN)

Once you have logged into one of the COE Linux machines (locally or [remotely](https://nuforge.coe.neu.edu/gf/project/support/wiki/?pagename=RemoteAccess)), you need to source “setup.csh” or “setup.sh” located at ```/ECEnet/Apps1/sce/20121009/bin/``` depending on whether your shell is a [t]csh or bash. The default shell is the tcsh. You can identify the shell type by using the ‘SHELL’ environment variable:

~~~
echo $SHELL
~~~

Then we can source the setup file as follows:

~~~
source /ECEnet/Apps1/sce/20121009/bin/setup.csh
~~~

After sourcing the setup file, you are ready to run the SpecC compiler ```scc``` at your command line:

~~~
scc --help
~~~

You can get help on the command line options of the SpecC compiler and any of the ```sir_xxx``` tools by using:

~~~ sh
man <_command_>
~~~

The installation directory of the SpecC tool set can be accessed using the environment variable ```$SPECC```

## 2) Hello World Example

The below procedure walks you through a simple “Hello World” SpecC example:

- Make sure that your SpecC environment is setup so that the SpecC reference compiler 'scc' can be run at command line and the environment variable '$SPECC' is set to the installation directory (outlined above).
- Create a work directory: ```mkdir simple_example```
- Change the current working directory to the newly created directory. ```cd simple_example```
- Copy the SpecC source file for the [HelloWorld](/gf/project/specc/wiki/?pagename=HelloWorld&parent_page=Intro) program from the examples directory into the newly created directory

~~~
cp $SPECC/examples/simple/HelloWorld.sc 
~~~

- Compile the SpecC specification using the SpecC reference compiler.

~~~
scc HelloWorld -sc2out -vv -ww
~~~

- If the sources do not have any errors, ‘scc’ generates a binary that has the same name as the design name along with intermediate SpecC and C++-source files. 

~~~ shell
> ls 
HelloWorld.cc
HelloWorld.o
HelloWorld.si
~~~

- Run the example using the newly created binary to see its output:

~~~ sh
> ./HelloWorld
~~~

- Another possible flow is by creating intermediate SpecC Internal Representation (SIR) files instead of compiling the entire design in one go. In this flow, the ‘.sir’ files for all the modules/files in the design are pre-compiled and then the final binary is created in a separate step:

~~~ shell
> scc HelloWorld -sc2sir -vv
> ls *.sir
HelloWorld.sir
> scc HelloWorld -sir2out -vv 
> .HelloWorld
Hello World!
~~~

*   SpecC command line tools (‘sir_xxx’) can then be used to manipulate ‘.sir’ files:
    
~~~ shell
> man sir_list
> sir_list -t HelloWorld.sir
behavior Main
> man sir_tree
> sir_tree -bltc HelloWorld.sir
B i l behavior Main 
~~~

Congratulations, you have run your first SpecC example. Now feel free to explore the language. You may want to look at the tutorial about  SpecC SLDL and the design methodology  [part 1](http://www.cecs.uci.edu/~doemer/publications/ESC_02_1.pdf),  [part 2](http://www.cecs.uci.edu/~cad/publications/conferences/2000-04/esc02.349.pdf) next.