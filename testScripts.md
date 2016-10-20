[up](programmingNotes.md)

# separate scripts that perform tests on orgFixLinks.py

## AutomaticTests1.py

Create two short simple test org files.

File 1 links to file 2, which links back to file 1.  AutomaticTests1.py does things like
move file 2 and verify that orgFixLinks.py fixes resulting broken link in file 1.

The tests in AutomaticTests1.py do not completely test all aspects of
orgFixLinks.py, but have value as an indicator.

## regexForVariousLinksInOrgMode1.py

see [notes on regular expressions](regexNotes.md)

### more to do (TODO)

* AutomaticTests1.py needs a test of symlink repair capability (rewrite)

* AutomaticTests1.py needs a test of previous filename repair capability (rewrite)
