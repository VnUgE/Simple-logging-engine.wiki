Welcome to the Simple-logging-engine wiki!

## What it does:
The Simple Logging Engine is a command line program that simply creates a Log.txt file with a data-time stamp in the directory commanded. It prints an input string to the file with a timestamp. This program was intended to be used for a future project by wrapping all commands in a single binary. 

Takes cli arguments to write log files.

Everything is handled through the command line so it can be implemented into any existing project to simply write log txt files. 

## Roadmap:
   Directive expansion and feature expansion
   
## Commands

**write** - write command to log file
 Syntax: write path:c:\ "message"

**start** - start a new log (clean old log file if there is one) 
 Syntax: start path:c:\

**clean** - delete old log and log direcotries
 Syntax: clean path:c:\

Thats it for now!
