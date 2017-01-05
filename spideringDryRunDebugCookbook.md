[up](spiderFromGivenFileCookbook)

# spider starting from given file, dry run & debug in pudb

## `python -O orgFixLinks.py -uHndDlq -f /home/username/Documents/myFilename.org -L debug -N 100 -t 60`

### explanation of required arguments

#### [`-d, --debug`](debugMode)
required to debug via pudb

#### [`-D, --dryRun`](dryRunMode)
required to do a dry run

#### `-f /home/username/Documents/myFilename.org`
a starting file must be identified in order to spider

### explanation of optional arguments

#### [`-O`](skipAssert)

#### [`-u, --userFixesLinks`](userFixesLink)

#### [`-H, --addHeader`](addHeader)

#### `-n, --noSpideringStopViaKeystroke`
user cannot stop spidering by hitting enter key.

#### [`-l, --showLog`](showLog)
this is a mixed blessing.  on the one hand, you can inspect how each file would
be rewritten.  on the other hand, having the script stop after each file and
display the log slows things down tremendously.

#### [`-q, --quickMode`](quickmode)
speed things up at the risk of missing the latest file revisions

#### `-L, --loggingLevel`
`-L debug` means log at info level and higher.  if you log at debug level
(default; no flag needed), the resulting log file can be very long, but is
useful for debugging.

#### `-N, --maxFilesToSpider`
max number of files to walk; an integer.  

#### `-t, --maxTimeToSpider`
quit on timeout.
