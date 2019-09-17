# Debugging with DDD

[DDD](http://www.gnu.org/software/ddd/) (Data Display Debugger)  is a graphical front-end to gdb. All options described above are available from within DDD. On top the capabilities of gdb, DDD correlates the debugged location with the current location in your source code (actually showing SpecC code), provides graphical display of important variables and way more features to be named here. 

To start debugging using DDD, consider using the following DDD configuration [file](https://nuforge.coe.neu.edu/gf/download/wikifiles/110/281/ddd.conf.tar.gz). Extract the archive in your home directory (attention this command will overwrite any existing DDD configuration): 

~~~
cd
tar xzf ddd.conf.tar.gz 
~~~

This configuration file configures a few (for me) essential elements: 

*   Insert the execution control buttons into window. This avoids having the main window an the execution control window open simultaniously, while one will hide the other. 
*   Change input behavior so that text can be entered into a text box even if the mouse does not point to it (note that the text box still has to be selected before hand). 
*   Adds SpecC specific buttons to DDD: 
*   **Main** jump to the main() method of behavior Main -- jump to the starting point of execution. 
*   **Sim_State** print the simulator state in the gdb console window (see example above).
*   **Now **add print of the current virtual time into the visualization field above. 

<div>Happy debugging!</div>