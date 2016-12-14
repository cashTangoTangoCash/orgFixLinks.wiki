[up](usageCookbook)

# command line usage blurb

In terminal, typing `orgFixLinks -h` prints the usage message:

>flags with no input argument:

>-`h, --help`: show this help blurb

>-`u, --userFixesLinks`: when automatic link repair fails and it makes sense to do so, prompt user to fix broken links manually (menu-driven)

>`-n, --noSpideringStopViaKeystroke`: normally spidering can be stopped via typing anything then hitting enter key; -n disables this.  also set by -d.

>`-d, --debug`:  run script in pudb.  additionally sets -n.

>`-D, --dryRun`:  make no changes to org files on disk.  make a copy of database and make changes to the copy.  suggestion: alternate between dry run and normal mode in a test sequence.

>`-l, --showLog`:  use pager less to display log file after operating on each org file; this gives you time to inspect a rewritten org file in dry run mode before it's reverted to original

>`-b, --noBackup`: do not make .bak copy of org file before replacing it on disk

>`-q, --quickMode`: when a file has been recently spidered, just look up outward links in database and move to next file to spider, rather than making full representation, repairing links, etc;  intention is to speed things up

> 

>flags that require input argument:

>`-f, --inputFile`:  supply a file to begin spidering; if no -f, all org files in /home/username/Documents are walked

>`-L, --loggingLevel`:  logging to take place above this level.  valid inputs: None, debug, info, warning, error, critical;  default value None

>`-N, --maxFilesToSpider`:  max number of files to spider, an integer

>`-t, --maxTimeToSpider`: max time to spend spidering (seconds)

> 

>`python -O`:  `-O` flag turns off assert statements in the script `orgFixLinks.py`.  Assert statements identify associated preconfigured error conditions.  Suppressing them via `-O` flag speeds up script execution.

> 

>example call:

>`python -O orgFixLinks.py -uD -f /home/userName/Documents/myOrgFilename.org -N 20 -t 300`

> 

>a separate script that carries out some automated tests of this script is orgFixLinksTests.py 
