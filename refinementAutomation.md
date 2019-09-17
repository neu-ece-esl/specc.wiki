**<span style="font-size: xx-large;">Refinement Automation</span>**

While SCE itself offers great flexibility in exploring design alternatives through the interactive GUI, it can be cumbersome to repeat the same refinement steps multiple times. One would have to enter the same decisions over and over again, which just takes too much time. This page is dedicated to approaches on how to automatically replay a set of existing refinement decisions.

The SCE refinement steps are implemented in individual refinement tools (e.g. [scar](http://www3.ece.neu.edu/~specc/sce/sce-manual/r6191.html), [scos](http://www3.ece.neu.edu/~specc/sce/sce-manual/r6311.html), [scnr](http://www3.ece.neu.edu/~specc/sce/sce-manual/r6419.html), [sccr](http://www3.ece.neu.edu/~specc/sce/sce-manual/r6511.html)). These tools get instructed what to refine by annotations in the input SIR model. The following alternatives exist for automating the refinement process.

*   **Makefiles**  
*   **GUI Tester**

# <a name="makefile"></a>Makefile-Controlled Refinement

Since each refinement step is the execution of a refinement tool, each refinement can be captured in a Makefile. Generally, the following steps are necessary for each refinement:

1.  Annotate refinement decisions into input model
2.  Import required database elements
3.  Execute refinement

Calling the annotation, import and refinement tools directly has the advantage of the fastest refinement (no GUI overhead). However, sometimes detailed information about command line arguments and options are necessary.

An example of automatic refinement through Makefiles can be found at:

<pre class="code">> cd ~specc/examples/multiswarm
</pre>

# <a name="GUI"></a>Using GUI Tester for Automatic Refinement (Flying Windows)

The GUI tester was initially developed to test the behavior of the SCE application itself. However, the GUI tester can be handy when automatically refining a specification. The GUI tester is driven by Pyhton scripts. The calls in the python script can utilize some of the intelligence of the SCE gui itself. Thus any automation requires less internal detailed knowledge about the refinement procedure thus it is at a higher level of abstraction than the Makefile approach above. As a disadvantage, the GUI tester will open up the GUI, thus an X11 connection is necessary and you will see "**Flying Windows**".

The GUI tester will emit inputs into the GUI application, to be precise events into the QT event loop). These events emulate the inputs a user would give when operating SCE manually. In result, each window for refinement decisions will open and values will be entered "magically". On the down side, error handling and stability is not as evolved as in the Makefile approach above.

To get started with an automation using the GUI tester, please checkout the project _**templateGui**_:

<pre class="code">>  svn co file:///home/student/specc/examples/templateGui
</pre>

The template contains one exploration (_**expl1**_).

<pre class="code">> cd templateGui/expl1</pre>

Input to the refinement for this example is captured in:

<pre class="code">> vi testBehaviors.sc
</pre>

The script capturing refinement is captured in:

<pre class="code">> vi expl1.py
</pre>

The script stepwise goes through the same steps as a manual refinement a user would perform manually, e.g. importing the sc source file, creating a project, setting top level ... The [GUI Tester API](http://www.ece.neu.edu/~specc/sce/scetester.html) describes possible manipulation on a project from Python.

To get started, create a copy of the template. Then, modify sources and the script.

Start the automatic refinement by:

<pre class="code">> make test
</pre>

When an error is detected (hopefully and not just hanging), the GUI tester will close with an error message. To aid development of new scripts, the tester can be instructed to stop on the first error and keep the GUI open.

<pre class="code">> make test TEST_PAR=-i
</pre>

A fast way to develop a new refinement script is to iteratively write the initial Python script, then run it interactively:

1.  Capture initial script
2.  Run refinement in interactive mode (TEST_PAR=-i)
3.  Most likely your script will fail. Try to understand in which refinement the error happened.
4.  In still open GUI, learn about next refinement options. Capture those options in Python script and go back to (2).

_Enjoy the automatic refinement options._

## 64-bit and GUI based Refinement

We are working on making SpecC/SCE usable on the COE / ECE 64bit machines. The project _**templateGui**_ has already been updated. To achieve transparent execution on all systems for your own refinement, some definitions need to be generalized. Please ensure that the following definitions are in Makefile.macros (and remove previous ones).

Use latest SCE installation

<pre class="code">SPECC          = /ECEnet/Apps1/sce/latest
</pre>

Update to newer PYTHON_DIR  (2.7.7).

<pre class="code">PYTHON_DIR      = /ECEnet/home/student/specc/pkg/Python-2.7.7
</pre>

Update path to PyQT source and to the side packages

<pre class="code">PYQT_DIR       = /ECEnet/home/student/specc/pkg/<u>PyQt</u>[?](/gf/project/specc/wiki/?pagename=PyQt&parent_page=refinementAutomation)-commercial-3.17.3
PYQT_LIBDIR     = $(libdir)/python2.7/site-packages
</pre>

Update path the current installation of sce (for access to the python refinement modules)

<pre class="code">SCE_DIR                = /ECEnet/home/student/specc/sce/current
</pre>

Update path to the scetester.py (which coordinates the GUI based refinement)

<pre class="code"># needed for scetester.py
TEST_DIR       = /ECEnet/home/student/specc/examples
</pre>

Note that all the definitions above (with different values) are already present in your Makefile.macros. If they are not, then you are probably looking at the wrong file.