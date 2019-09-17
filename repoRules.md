**<span style="font-size: x-large;">SpecC Repository Rules and Layout</span>**

# Layout

# Rules

## Development

## Promoting Changes on Branch to Trunk

Once all the changes on branch are validated to be working they can be promoted to the main trunk. After promotion (merging to main trunk), the changes will be visible to everybody. 

The following description assumes that the database is developed under branch named gdbIss_dev. For ease of adaptation, lets use some variables.  

<pre class="code"># branch name
setenv BR_NAME gdbiss_dev
# which component to work on
setenv BR_COMP db/sce</pre>

*   Update branch with all changes from trunk. Assumes that a checkout under branch name exists.

<pre class="code">cd $BR_NAME/$BR_COMP
</pre>

*   Get version number of last update to branch

<pre class="code">> svn log | grep merge
merged changes from trun@253:trunk@469 into branches/$BR_NAME
</pre>

*   Update branch with trunk changes

<pre class="code">svn merge -r 470: file:///home/student/specc/svn/proj/sce/trunk/$BR_COMP</pre>

*   In case of conflicts in merge postpone the conflicts, and then manually update the working copy using diffuse

<pre class="code">diffuse Conflict file
# if the changes that you want to keep is a combination of incodming and local changes
svn resolve --accept working conflict_file 
or 
# if the incoming changes are what you want to keep
svn resolve --accept theirs-full conflict_file 
or 
# if the existing changes are what you want to keep
svn resolve --accept our-full conflict_file 
</pre>

       Repeat the above steps for all the conflct_file, Make sure you have resolved all conflicts

<pre class="code"> svn status 
</pre>

*   Commit changes to updated branch (after validation of course and after fixing conflicts)

<pre class="code">svn commit -m "updated branch merged changes until trunk@502"</pre>

*   Create fresh checkout of trunk component

<pre class="code">cd <someTempDir>
svn co file:///home/student/specc/svn/proj/sce/trunk/$BR_COMP sce_trunk
cd sce_trunk</pre>

*   Merge changes from Branch to Trunk

<pre class="code">svn merge --reintegrate <span class="Apple-style-span" style="font-family: Consolas,Menlo,Monaco,'Lucida Console','Liberation Mono','DejaVu Sans Mono','Bitstream Vera Sans Mono','Courier New',monospace,serif; line-height: 15px; white-space: pre;">file:///home/student/specc/svn/proj/sce/branches/$BR_NAME/$BR_COMP</span></pre>

Validate, Validate, Validate. Then, commit changes to trunk

<pre class="code">svn commit -m "Updated trunk with changes from branch $BR_NAME, describe new feature here" </pre>