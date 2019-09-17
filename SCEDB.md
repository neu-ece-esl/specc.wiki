<span style="font-size: xx-large;">Modifying the SCE Database</span>

This section describes how to extend the SCE Database with own components.

### 1) Checkout existing database (into the folder sce_db)

<pre class="code"> > svn co file:///home/student/specc/svn/proj/sce/trunk/db/sce sce_db
</pre>

### 2) Adjust paths in Makefile.macros

Typically look for (prefix, SPECC, and db_prefix, SPECC_DIR variables). Here in db change:

<pre class="code">> cd sce_db
> vi Makefile.macros
</pre>

<pre class="code">prefix = /ECEnet/Apps1/sce/latest
SPECC_DIR = $(prefix)
</pre>

### 3) Compile the DB

<pre class="code">> source /ECEnet/Apps1/sce/latest/bin/setup.csh
> make
</pre>

### 4) Use the new DB

The path to the database is stored in .sce/scerc . Typically the .sce dir is located in the home directory. To use a different .sce dir, the environment variable SCERC_PATH has to be set. Create a new project directory that will use the new DB:

<pre class="code"> > mkdir myPrj
 > cd myPrj
</pre>

Create a setup file

<pre class="code">> echo "setenv SCERC_PATH "`pwd`"/.sce" > setup.csh
</pre>

Source setup file has to be done in every new shell. In result, SCE will remember the database location specific to that path (not changed yet, see next point)

<pre class="code">> source setup.csh
</pre>

Start SCE

<pre class="code">> sce
</pre>

Adjust the path to database. Open menu Edit -> Preference, goto Tab Database. Replace the prefix of all 4 entries with the path to your DB directory. For example change:

<pre class="code">/ECEnet/Apps1/sce/latest/share/sce/db/
</pre>

to

<pre class="code">/home/student/myStudent/myDBDir
</pre>

The updated database path information will be saved in the .sce/scerc in your project dir and will be persistent for your next SCE start. Just remember to source your project's setup.csh file each time you log in.

### 5) Utilize the new database on an example.

The user specificiation can be refined either manually or automatically

#### Manual

*   > Go to File -> Import -> direct to the specification user_spec.sc

Details for the new steps are available at in the sce refrence manual

#### Automatically

Follow the example described in [<u>refinementAutomation</u>](/gf/project/specc/wiki/?pagename=refinementAutomation).

### 6) Troubleshooting

You may customize the data base but when you execute your code, still the general database is used.  

     1\. There is a file scerc in the folder .sce in your home directory which points to the general data base in ECEnet. If you use the template GUI, your Makefile will point to that scerc. Make sure you correct the data base address in that file or have your local .sce/scerc in your project directory and your Makefile points to that.  

     2\. You might correct the database address in .sce/scerc both in your home directory and project directory, but still the database in /ECEnet is used. To solve this issue, find the directory .qt and check the file .sce/scerc there to make sure that it is pointing to the correct database address.  

Note: In case you want to have more than one customized database used by different projects, make sure that you remove ~/.qt/scerc.