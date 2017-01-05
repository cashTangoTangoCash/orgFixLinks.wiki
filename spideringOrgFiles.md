[up](basicScriptFeatures)

# spidering org files

org files typically contain links, including links to other org files.  In the
context of this script, 'spidering' refers to a method of determining org files
to operate on in a complete program run.  A list of org files to be operated on
is maintained.  As each file is operated on, its outgoing links to org files are
added to the list.  A file that has already been operated on in the current run
is not added to the list.

see also: [blacklisting](blacklisting)
