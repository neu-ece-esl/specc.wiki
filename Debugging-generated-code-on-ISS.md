<p><strong><span style="font-size: x-large; ">Debugging Generated Code on ISS</span></strong></p>
<p>Usually this should not be necessary, as our code is <em><strong>correct by construction. </strong></em>In the rare case that you are still inclined to look into the details, here is how.&nbsp;</p>
<h1>ARM9, ARM7 on OVP</h1>
<p>A general description of debugging on OVP simulators is available <a href="http://www.ovpworld.org/download/release/OVPsim_Debugging_Applications_with_GDB_User_Guide.pdf">here</a>.</p>
<p>The SpecC wrapper for OVP is by default not compiled to support a remote debugger. To do so, recompile the wrapper with -DGDB. By default it listens for debug connections on GDB_PORT 9000.</p>
<p>Then, when running the simulation, it will block and wait for the remote debugger connection. Start a gdb or ddd cross-debugger in a separate process. For ddd, you can point it to a different inferior gdb backend via:</p>
<pre class="code">
  ddd --debugger $IMPERAS_HOME/.../arm-elf-gdb<br /></pre>
<p>&nbsp;</p>
<h1>ARM7TDMI on SWARM ISS</h1>
<p>First off, be warned! Debugging the code running on top of the swarm ISS is not&nbsp;the nicest thing in the world. Try to avoid it if at all possible. For example, use the OVP model of the ARM7 and use the method described above.&nbsp;</p>
<p>1) Use the debug checkout. It will give a prompt to set breakpoints and run&nbsp;the code step by step.</p>
<p>2) To see where you are while debugging in SWARM.</p>
<p>2.1) Startup an emacs (in separate windows)</p>
<p>Start the emacs server mode</p>
<pre class="code">
   M-x server-start</pre>
<p>2.2) Generate userCode.nm, userCode.nm.asm. Done by the makefile automatically.</p>
<p>2.3) Call your simulator and pipe the output through swarmTrace:</p>
<pre class="code">
swarm &lt;your user options to your simulator&gt; | swarmDbgTranslate ARM/userCode.nm - ASM/userCode.asm</pre>
<p>2.4) Happy debugging</p>
<p>Now each time the ARM pipeline is shown, the addresses will be replaced by the assembly symbols,&nbsp;and the emacs window updats to the position in the assembly file.</p>
<p>2.5) TODO. Modify the makefile to generate an overall Source / assembly mix...&nbsp;That would be the extended version fo (3).</p>
<p>&nbsp;</p>
<p>3) Lookup a single symbol</p>
<pre class="code">
make lookup SYM=<u><symbolName></u><a href="/gf/project/specc/wiki/?pagename=%3Caddress%3E&amp;parent_page=targetDebug">?</a></pre>
<p>Gives back the counter part. Also tries to generate a source / assembly mixed version of the&nbsp;code.</p>
<p>4) Watch points SWARM</p>
<p>To analyze a memory corruption ...</p>
<p>Compile SWARM with debug symbols (make clean debug).</p>
<p>Compile system simulation with debug symbols (-g -G),</p>
<p>For read access trace, set breakpoint in</p>
<pre class="code">
armproc.cpp:389          switch (m_pCoreBus-&gt;bw)</pre>
<p>with the condition: &nbsp;addr == &lt;addr you want to trace&gt;</p>
<p>For a write access trace, set breakpoint in</p>
<pre class="code">
armproc.cpp:626   if(m_addrPrev &gt;=  UNCACHED_BASE &amp;&amp; m_pCoreBus-&gt;A &lt;= UNCACHED_TOP)  //addr</pre>
<p>with the condition: this-&gt;m_addrPrev == &lt;addr you want to trace&gt;</p>
<p>Print the current SWARM state, type in DDD console:</p>
<pre class="code">
p pArm-&gt;<u>DebugDumpCore</u><a href="/gf/project/specc/wiki/?pagename=DebugDumpCore&amp;parent_page=targetDebug">?</a>()</pre>
<p>5) Debugging via an Execution Trace</p>
<p>When linked against lib/trace/libswarm.a, the ISS produces a trace file&nbsp;swarm.trace which track every function call, return and interrupt. This</p>
<p>gives a good overview of what happens in the processor.&nbsp;swarm.trace however only contains PC addresses. To translate those into</p>
<p>function names use:</p>
<pre class="code">
functionTrace &lt;userCode.nm&gt; swarm.trace -c</pre>