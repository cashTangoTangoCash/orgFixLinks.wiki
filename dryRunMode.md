[up](basicScriptFeatures.md)

# dry run mode `-D, --dryRun`

No change will be made to any org file on disk.  A copy of sqlite database is
made and changes are made to the copy and not to the original.

To inspect how your org file would have been transformed if you were not in dry
run mode, use `-l` flag.  While log file is displayed in terminal, use another
terminal or a text editor to view your org file, which is temporarily in the
processed state.  Once you exit the pager that is displaying the log file, the
script will revert the org file to the pre-processed state.
