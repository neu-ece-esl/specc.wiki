**<span style="font-size: xx-large;">Processors with ISS</span>**

The following processors have been integrated into SCE with Instruction Set Simulators (ISS).

<table width="80%" cellspacing="1" cellpadding="1" border="1">

<tbody>

<tr>

<td>**Processor**</td>

<td>**ISS**</td>

<td>**Operating System**</td>

</tr>

<tr>

<td>[ARM7TDMI](#arm7tdmi)</td>

<td>[SWARM](#swarm), [OVP](#ovp)</td>

<td>[OSNONE](#osnone), [uC/OS-II](#ucos)</td>

</tr>

<tr>

<td>[ARM 926EJS  
](#arm926ejs)</td>

<td>[OVP](#ovp)</td>

<td>[OSNONE](#osnone), [uC/OS-II](#ucos), [RTEMS](#rtems)</td>

</tr>

<tr>

<td>[Blackfin BF527](#bf527)</td>

<td>[GDB ISS](#gdbiss)</td>

<td>[OSNONE](#osnone), <span style="text-decoration: underline;"></span> [RTEMS](#rtems)</td>

</tr>

<tr>

<td>[LEON 3](#leon3)</td>

<td>[CUSTOM](#leoniss)</td>

<td>[OSNONE](#osnone)</td>

</tr>

</tbody>

</table>

# 1\. Processors

## <a name="arm7tdmi"></a>1.1 ARM7TDMI

Uses AHB2.0 Bus.

Integration Credit: Gautham Sachdeva [[1](#gautham_arm)]

ATTENTIION The AHBDecoder is hard coded as of now. Addresses are 32bit. The highest nibble is equal to the slave number. Do not use slave 0 as it is used for internal purposes. Example for good number:  

  slave1   0x10000000 - 0x1FFFFFFF

## <a name="arm926ejs"></a>1.2 ARM926EJS

Uses AHB2.0 Bus.

Integration Credit: Pablo Salinas Bomfim [[2](#Bomfim)]

ATTENTIION The AHBDecoder is hard coded as of now. Addresses are 32bit. The highest nibble is equal to the slave number. Do not use slave 0 as it is used for internal purposes. Example for good number:  

  slave1   0x10000000 - 0x1FFFFFFF

## <a name="bf527"></a>1.3 Blackfin BF527

Uses AHB2.0 Bus.

Integration Credit: Akash Agarwal (insert ref)

ATTENTIION The AHBDecoder is hard coded as of now. Addresses are 32bit. The highest nibble is equal to the slave number. Do not use slave 0 as it is used for internal purposes. Since be BFin uses the Asynchronous Memory Bus for communication with HW components, a very limited address range can be used:  

  slave2  0x20000000 - 0x203FFFFF

Debugging: create .gdbinit file in PE directory (which contains userCode). Then start virtual platform. Then start bfin-elf-gdb in the same directory. It will automatically connect to the processor in the virtual platform.

## <a name="leon3"></a>1.4 Leon 3

# 2\. Instruction Set Simulators (ISS)

## <a name="swarm"></a>2.1 Software ARM (SWARM)

Cycle accurate simulator.

Integration Credit: Gautham Sachdeva [[1](#gautham_arm)]

**Debugging:** Very rudimentary debugging capabilities. Needs to link against dedicated debug library (TODO describe).

## <a name="ovp"></a>2.2 Imperas OVP

Just in time compiled ISS.

Integration Credit: Pablo Salinas Bomfim [[2](#Bomfim)]

**Debugging:** in PE's directory where _userCode_ is generated. create file ".gdbinit", then start VP. ISS will wait on random port.

## <a name="gdbiss"></a>2.3 GDB ISS

ISS based on the GNU GDB. Instruction accurate.

Integration Credit: Akash Agarwal (insert ref)

**Debugging:** in PE's directory where _userCode_ is generated. create file ".gdbinit", then start VP. ISS will wait on random port.

## <a name="leoniss"></a>2.4 Leon Custom ISS

# 3\. Operating Systems

## <a name="osnone"></a>3.1 OSNone

No operating system. All behaviors need to be statically scheduled. No internal channels are allowed!

## <a name="ucos"></a>3.2 uC/OS-II

Fixed priority scheduling. Each task needs to have unique priority. Use priorities (1-10).

Integration Credit: Gunar Schirner, Gautham Sachdeva [[1](#gautham_arm)]

## <a name="rtems"></a>3.3 RTEMS

Fixed priority scheduling.

Integration Credit: Rohan Kangralkar (insert ref)

# References

1.  <a name="gautham_arm"></a>G. Schirner, G. Sachdeva, A. Gerstlauer, R. Dömer: "<span style="font-weight: bold;">Embedded Software Development in a System-level Design Flow</span>", Proceedings of the International Embedded Systems Symposium, "[Embedded System Design: Topics, Techniques and Trends](http://dx.doi.org/10.1007/978-0-387-72258-0_25)" (ed. A. Rettberg, M. Zanella, R. Dömer, A. Gerstlauer, F. Rammig), Springer, Irvine, California, May 2007\. [pdf](http://www.cecs.uci.edu/%7Edoemer/publications/IESS_07_25.pdf)
2.  <a name="Bomfim"></a>Pablo Salinas Bomfim, Andreas Gerstlauer, "[Integration of Virtual Platform Models into a System-Level Design Framework](http://users.ece.utexas.edu/%7Egerstl/publications/UT-CERC-10-02.OVP.pdf)," CERC, UT Austin, Technical Report UT-CERC-10-02, August 2010.