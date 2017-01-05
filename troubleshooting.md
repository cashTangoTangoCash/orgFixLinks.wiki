[up](home)

# minimal troubleshooting

First, [run orgFixLinksTests.py](testOrgFixLinks).  If this script reports
any failure, orgFixLinks.py must be debugged, and ideally the bug is added to
orgFixLinksTests.py.

Most of the problems [the original developer](origDevBackground) has had with
this script have been programming errors.  There seems to be little a user can
do without knowledge of Python, SQLite, etc.

# going a little deeper with troubleshooting

In addition to the output of orgFixLinksTests.py, a user can examine the log
files written by orgFixLinks.py.  At the end of a run of orgFixLinks.py, the
number of warnings and errors are printed to the terminal.  Find warnings and
errors in the log file by searching for WARNING and ERROR.  The messages in the
log file are often distinct from one another, and can be traced to lines of code
in orgFixLinks.py.

orgFixLinks.py has a command line option for running in the debugger pudb.  The
script is quite long, so it helps to have an idea where to set a breakpoint.
The log file is useful here.  The line `pudb.set_trace()` can be added anywhere
in the script, and the debugger will start at that point.

As the script spiders many diverse org files, unanticipated bugs appear with
regularity.  Many bugs not tremendously hard to fix, and the script improves.
Open source software is ideal for this situation.  This project would really
benefit from mutliple developers each attacking their own collection of org
files, rather than one developer attempting to figure out why the script is
having trouble with the particular sets of files on inaccessible machines.
