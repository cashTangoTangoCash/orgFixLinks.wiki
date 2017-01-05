[up](usageCookbook)

# command line usage blurb

In terminal, typing `orgFixLinks -h` prints the usage message:

	`Before running orgFixLinks.py on your org files, first run orgFixLinksTests.py, and resolve any errors it reports

    example of running orgFixLinks.py:
    python -O orgFixLinks.py -uD -f /home/userName/Documents/myOrgFilename.org -N 20 -t 300

    flags with no input argument:
    -h, --help: show this help blurb
    -H, --addHeader: add a header to org files; default is to not add a header to any org file
    -u, --userFixesLinks: when automatic link repair fails and it makes sense to do so, prompt user to fix broken links manually (menu-driven)
    -n, --noSpideringStopViaKeystroke: normally spidering can be stopped via typing anything then hitting enter key; -n disables this.  also set by -d.
    -d, --debug:  run script in pudb.  additionally sets -n.
    -D, --dryRun:  make no changes to org files on disk.  make a copy of database and make changes to the copy.
    -l, --showLog:  display log file in terminal after operating on each org file; this gives user time to inspect a rewritten org file in dry run mode before the file is reverted to original
    -b, --noBackup: do not make .bak copy of each org file before replacing it on disk
    -q, --quickMode: when a file has been recently spidered, just look up outward links in database and move to next file to spider, rather than making full representation, repairing links, etc;  intention is to speed things up

    flags that require input argument:
    -f, --inputFile:  supply a file to begin spidering; if no -f, all org files in /home/username/Documents (default) are walked; see also -F, --folderToSpider
    -L, --loggingLevel:  logging to take place above this level.  valid inputs: None, debug, info, warning, error, critical;  default value None
    -N, --maxFilesToSpider:  max number of files to spider, an integer
    -t, --maxTimeToSpider: max time to spend spidering (seconds)
    -F, --folderToSpider: specify a folder to spider in (will spider in this folder and subfolders recursively); default is /home/username/Documents

    useful python flags:
    python -O:  -O flag turns off assert statements in the script orgFixLinks.py.  Assert statements identify associated preconfigured error conditions.  Suppressing them via -O flag speeds up script execution.
    At current state of development of orgFixLinks.py, it is recommended to not use the -O flag.

    files that affect the behavior of orgFixLinks.py:
    pastInteractiveRepairs.csv: contains data from past runs of orgFixLinks.py in which a user interactively repaired broken links

    orgFilesDryRunCopy.sqlite, orgFiles.sqlite: sqlite database used by orgFixLinks.py

    .OFLDoNotSpider: each line is a pattern corresponding to files or folders that will not be spidered.  Each line is interpreted to match files/folders on disk using the Python module glob.glob.
    Any folder will blacklist all files whose path contains that folder.

    .OFLDoNotRepairLinks:  same as .OFLDoNotSpider, but broken links to matching files/folders will not be repaired.  Also, the matches will not be used to repair broken links.`
