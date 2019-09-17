### Developing Tools using SIR

# Overview

The SpecC compiler and other SpecC tools use the SIR as their internal data structure to store, maintain and modify the design models. Also, the SIR is used to read and write designs from/to external files which can be in readable text or in binary format. Readable text files containing SpecC source code usually end with .sc, whereas binary SpecC files have the suffix .sir and therefore are simply referred to as SIR files.

As shown in Figure 4, the SpecC system consists of several layers of design representations and interfaces. At the highest level, a Graphical User Interface (GUI) is used for interaction with the user. Alternatively, a Command Line Interface (CLI) to the SpecC tools is available which, for the advanced user, allows direct control of the tools and the use of skript languages (shells). Both of these interfaces operate on external design representations, namely SIR files.  

Internally, for the in-memory representation, the SIR provides an Application Procedural Interface (API), as mentioned earlier. As shown in Figure 4, this SIR API consists of two layers, namely the Kernel (layer 1) and the Hierarchy Layer (layer 2). The Kernel, as the innermost design representation,represents the lowest level of abstraction in terms of API methods.  
Use of these methods requires very detailed knowledge about the internals of the SIR data structure. No semantic or syntactic error checking is performed. The user is in full responsibility for memory allocation/deallocation, insertion/removal of objects, and pointer consistency.  
Due to these issues, direct use of kernel methods should be avoided whenever possible.

For the SpecC tool programmer, the Hierarchy Layer and its API provides the right level of abstraction. Here, the API layer 2 offers easy-to-use  
methods which guarantee consistency of the data structure after each call (even in case of errors). Guaranteed consistency means that the design is a valid and legal SpecC model at any time. Syntactic and semantic checking is performed for every call. If an operation fails, an error is reported to the caller and the SIR data structure is left unmodified (unless otherwise documented). Memory allocation/deallocation is automatically performed with the creation and deletion of objects.

Please see the complete SIR documentation in the development documents folder](https://nuforge.coe.neu.edu/gf/project/specc/docman/?subdir=25).

# API Description / Doxygen

A description on the open web is not available. Instead, directly browse the files on the file system. Open the browser on a Linux machine that has access to the file system. Use "File" -> "Open File":

Layer 2 (normal access):

/home/student/specc/public_html/sce/sir_doc_doxygen/Layer2/index.html

Layer 1 (scc internal access)

/home/student/specc/public_html/sce/sir_doc_doxygen/Layer1/index.html

# Using Eclipse for API Exploration

Create new checkout of scc. Create project in Eclipse for scc. Open properties of the project under development. Under "References" check  the SCC project. Now, auto completion should work for the SIR API.