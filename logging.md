[up](programmingNotes.md)

# logging

This script uses the logging module in python.

The flag that sets logging level is somewhat confusing: `-L debug` means you
only want logging at level info and higher.  

[I](origDevBackground.md) tend to use the command line to grep for things of
interest in it.

`cat logfilename | grep "text of interest" | less`

The debugger pudb often seems more useful, with the log file as a complement.
Sometimes there is an error that is apparent in the log file but would be hard
to notice in pudb.

## references

<https://automatetheboringstuff.com/>

## more to do (TODO)

The resulting log file is currently not very human readable, by
which [I](origDevBackground.md) mean it is overly difficult to follow program
execution by reading this log file line by line.  effort could be made to format
the log file for increased readability.

In debug mode, log file can become quite large when operating on many files.
