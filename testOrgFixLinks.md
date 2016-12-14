[up](usageCookbook)

# run some automated tests of orgFixLinks on your machine

## getting ready

1.  open a terminal & cd into the folder where you put the scripts
    orgFixLinks.py and orgFixLinksTests.py

2.  if you installed a virtualenv, do a few steps in [virtualenv setup](virtualenvSetup)

## in terminal, enter: `python orgFixLinksTests.py`

Numerous automated tests will run.  Some tests write files and or folders to
your hard drive.  The user does not need to do anything.  On my machine, the
runtime of orgFixLinksTests.py is about 40 seconds.

If any problems are found, a message will appear in the terminal, and you should
not use orgFixLinks.py to edit files on your machine.  If all tests pass, there
may still be problems with orgFixLinks.py, because orgFixLinksTests.py does not
test everything.
