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