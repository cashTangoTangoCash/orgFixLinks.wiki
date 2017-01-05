[up](operateOnEveryFileCookbook2)

# operate on every file, dry run

## `python -O orgFixLinks.py -udDlq -L debug -N 100 -t 60 -F /home/username/folder1`

### explanation of required arguments

#### [`-D, --dryRun`](dryRunMode)
required to do a dry run

#### [`-d, --debug`](debugMode)
required to do debug mode

#### `-F, --folderToSpider`
followed by name of folder to recursively walk org files in

### explanation of optional arguments

#### [`-O`](skipAssert)

#### [`-u, --userFixesLinks`](userFixesLink)

#### [`-H, --addHeader`](addHeader)

#### [`-l, --showLog`](showLog)
this is a mixed blessing.  on the one hand, you can inspect how each file would
be rewritten.  on the other hand, having the script stop after each file and
display the log slows things down tremendously.  in debug mode, a breakpoint can
also pause execution, so -l is less necessary

#### [`-q, --quickMode`](quickmode)
speed things up at the risk of missing the latest file revisions

#### `-L, --loggingLevel`
`-L debug` means log at info level and higher.  if you log at debug level
(default; no flag needed), the resulting log file can be very long, but is
useful for debugging.

#### `-N, --maxFilesToSpider`
max number of files to walk; an integer.  if you really intend to walk every
file, omit this flag

#### `-t, --maxTimeToSpider`
quit on timeout.  if you really intend to walk every file, omit this flag
