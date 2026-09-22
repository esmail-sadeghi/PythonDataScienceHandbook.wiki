# CHAPTER 1:IPython: Beyond Normal Python

## Shell or Notebook?

- There are two primary means of using IPython that we’ll discuss in this chapter: the
IPython shell and the IPython notebook. 

## Accessing Documentation with ?

- The Python language and its data science ecosystem are built with the user in mind,
and one big part of that is access to documentation. Every Python object contains the reference to a string, known as a docstring, which in most cases will contain a concise
summary of the object and how to use it. Python has a built-in help() function that
can access this information and print the results.

## Accessing Source Code with ??

- Because the Python language is so easily readable, you can usually gain another level
of insight by reading the source code of the object you’re curious about. IPython pro
vides a shortcut to the source code with the double question mark (??)

## Exploring Modules with Tab Completion

IPython’s other useful interface is the use of the Tab key for autocompletion and
exploration of the contents of objects, modules, and namespaces

## Input and Output History

- Previously we saw that the IPython shell allows you to access previous commands
with the up and down arrow keys, or equivalently the Ctrl-p/Ctrl-n shortcuts. Addi
tionally, in both the shell and the notebook, IPython exposes several ways to obtain
the output of previous commands, as well as string versions of the commands them
selves. We’ll explore those here

## Underscore Shortcuts and Previous Outputs

- The standard Python shell contains just one simple shortcut for accessing previous
output; the variable _ (i.e., a single underscore) is kept updated with the previous out
put; this works in IPython as well

## Suppressing Output

Sometimes you might wish to suppress the output of a statement Or
maybe the command you’re executing produces a result that you’d prefer not to store
in your output history, perhaps so that it can be deallocated when other references are
removed. The easiest way to suppress the output of a command is to add a semicolon
to the end of the line

## IPython and Shell Commands

- When working interactively with the standard Python interpreter, one of the frustra
tions you’ll face is the need to switch between multiple windows to access Python
tools and system command-line tools. IPython bridges this gap, and gives you a syn
tax for executing shell commands directly from within the IPython terminal. The
magic happens with the exclamation point: anything appearing after ! on a line will
be executed not by the Python kernel, but by the system command line.

## Shell Commands in IPython

- You can use any command that works at the command line in IPython by prefixing it
with the ! character. 

## Passing Values to and from the Shell

- Shell commands can not only be called from IPython, but can also be made to inter
act with the IPython namespace.

## Errors and Debugging

- Code development and data analysis always require a bit of trial and error, and
IPython contains tools to streamline this process. 

## Controlling Exceptions: %xmode

- Most of the time when a Python script fails, it will raise an exception. When the inter
preter hits one of these exceptions, information about the cause of the error can be
found in the traceback, which can be accessed from within Python. With the %xmode
magic function, IPython allows you to control the amount of information printed

## Debugging: When Reading Tracebacks Is Not Enough

- The standard Python tool for interactive debugging is pdb, the Python debugger. This
debugger lets the user step through the code line by line in order to see what might be
causing a more difficult error. The IPython-enhanced version of this is ipdb, the
IPython debugger.
when the exception is raised.

## Profiling Full Scripts: %prun

- A program is made of many single statements, and sometimes timing these state
ments in context is more important than timing them on their own. Python contains
a built-in code profiler (which you can read about in the Python documentation), but
IPython offers a much more convenient way to use this profiler, in the form of the
magic function %prun.

## Line-by-Line Profiling with %lprun

- The function-by-function profiling of %prun is useful, but sometimes it’s more conve
nient to have a line-by-line profile report. This is not built into Python or IPython,
but there is a line_profiler package available for installation that can do this.

## Profiling Memory Use: %memit and %mprun

- Another aspect of profiling is the amount of memory an operation uses. This can be
evaluated with another IPython extension, the memory_profiler. 