[up](programmingNotes.md)

# error handling

Concepts and methods of error handling come from Sweigart **Automate the Boring
Stuff with Python** <https://automatetheboringstuff.com/>

goal: spider to keep going despite running into errors in processing a file

user defined error classes

[python -O](skipAssert.md): the -O flag turns off assert statements, of which there are many.

## more that could be done (TODO)

* assert statements seem to cause pudb to quit on error; desired behavior is to
  remain in pudb to examine the error
