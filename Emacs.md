# SpecC Development with GNU Emacs

[GNU Emacs](http://www.gnu.org/software/emacs/) is a highly customizable text editor which has plugins for almost everything (e.g. email and news reader, calendar, project planner). In the context of SpecC we will use Emacs as an editor and for compilation. 

### Syntax Highlighting

SpecC is an extension to ANSI-C, hence Emac's syntax highlighting for C will to a good job already. To make Emacs open SpecC code (*.sc, *.sh) in c-mode for highlighting, add the following lines to your <font face="courier new,courier">.emacs</font> file. 

~~~
;; use c-mode for SpecC files
(setq auto-mode-alist (cons '("\\.sc\\'" . c-mode) auto-mode-alist))
(setq auto-mode-alist (cons '("\\.sh\\'" . c-mode) auto-mode-alist))
(custom-set-variables
 '(load-home-init-file t t))
(custom-set-faces)
~~~

See also a complete [.emacs](http://www.ece.neu.edu/%7Eschirner/projects/sce/attach/51391721/emacs__3) file for other Emacs simplifications. 

### Compilation and Error Browsing

Emacs offers in editor compilations. To trigger a compilation hit: M-x compile.  It then shows in the command line at the bottom the make command: 

~~~
make -k
~~~

This would run the regular Makefile. Unfortunately, the SpecC compiler (scc) does not produce gcc compatible error outputs. To make the scc output parsable, we need to reformat it. To have this always available, create an .alias (Linux shell shortcut) to the conversion script. For this, edit your ~/.alias file: 

~~~
vi ~/.alias
~~~

Here add the following lines: 

~~~
# filter any make through the specc
alias make 'make \!:* |& /ECEnet/Apps1/sce-20100908/bin/scc2gccError'
~~~

As a result, any make call will be passed through the error parser that converts scc error messages into gcc compatible messages. It does not hurt to have this conversion always enabled, the script will not change regular gcc error messages. 

Next time, you compile within Emacs, it will be able to parse the compilation output. It detects any warnings and errors and highlights those in the code. By activating (clicking) a detected warning/error, Emacs will open the source file at the error location.

### What did we achieve?

With these simple steps, Emacs now supports syntax highlighting as well as SpecC compilation with parsing the compilation output.

### Remote File Edit / Compilation

[GNU Emacs](http://www.gnu.org/software/emacs/) has a software module for remote file editing called [Tramp](http://www.gnu.org/software/tramp/). It requires an SSH access to your file system. Remote compilation as described in [<u>Emacs</u>](/gf/project/specc/wiki/?pagename=Emacs) also works remotely. The pre-compiled Emacs binary for Windows ([available here](http://www.gnu.org/software/emacs/windows/Getting-Emacs.html#Getting-Emacs)) already contains the Tramp module. Open a remote file by:

```C-x C-f /<UserName>@<HostName>:<Path>```

If putty with pagent is installed on Windows, use the plink method instead to avoid the password request.

```C-x C-f /plink:<UserName>@<HostName>:<Path>```