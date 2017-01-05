[up](operateOnEveryFileCookbook2)

# operate on every file

## `python -O orgFixLinks.py -uHnq -L debug -N 100 -t 60 -F /home/username/folder1`

### explanation of required arguments

#### `-F, --folderToSpider`
followed by name of folder to recursively walk org files in

### explanation of optional arguments

#### [`-O`](skipAssert)
will speed up execution at the risk of ignoring some errors

#### [`-u, --userFixesLinks`](userFixesLink)

#### [`-H, --addHeader`](addHeader)

#### `-n, --noSpideringStopViaKeystroke`
user cannot stop spidering by hitting enter key.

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
