[up](home)

# Why orgFixLinks?

## Short answer

[I](origDevBackground) got sick of broken links in .org files
(<http://orgmode.org/>), was not finding a solution online
(<http://emacs.stackexchange.com/questions/5389/correcting-and-maintaining-org-mode-hyperlinks>),
and have been trying to learn Python.  Kill two birds with one stone, right?

This is a case of an [amateur](origDevBackground) scratching an itch.

This script aspires to belong to this category: <http://orgmode.org/worg/org-tools/>

Fixing the broken links in org files means rewriting the org files.
A user must be ready to restore from backups if the script malfunctions.  It's possible to
do a dry run and preview how a file will be rewritten.

## Long answer

[I](origDevBackground) wrote over *800 org files*, which reside on my local
disk.  It seems like more time is spent making notes than actually doing things.

Before this script, a raw printout of a typical file from my collection looked like:

![Fig 1: a typical org file, before processing](2016-10-16_12-12-08TypicalBeforeOrgFile.jpg)

Like those colors?  [See this](http://emacs.stackexchange.com/questions/15120/how-do-i-install-solarized-theme)

The above example has one web link, one link to an org file, and two links to
non org files.  For more on links in org mode,
see <http://orgmode.org/manual/Hyperlinks.html#Hyperlinks>.

[I](origDevBackground) have much longer org files, but they are not much more
complicated.  [I](origDevBackground) have not taken an interest in org mode
features beyond a simple outline, links to websites and local files, and
inserting timestamps.  [I](origDevBackground) use org files to take (too)
many simple notes on things that interest me.

Eventually, links to local files started to break.  Fixing links was boring and
time-consuming.

What broke links to local files?  [I](origDevBackground) constantly think of
better filenames.  [I](origDevBackground) constantly reorganize/rename
folders.  [I](origDevBackground) almost never delete a file, because each one
typically represents a topic [I](origDevBackground) want to continuously make notes about.

After manually fixing broken links for months/years, [I](origDevBackground)
got sick of it and wanted it done via computer automation.

[I](origDevBackground) didn't try very hard to find a solution to this online
because it seemed like a good practice problem for python scripting.

*The goals of this script:*

1.  repair links inside org files to files on local disk

2.  add a [header](header) to each org file consisting of a list of incoming links, outgoing
    links, and tags.  These headers are not added by default.

Tags in org mode: <http://orgmode.org/manual/Tags.html>

After the script operates on an org file, it looks like:

![Fig 2: a typical org file, after processing](2016-10-16_12-11-03TypicalAfterOrgFile.jpg)

The [header](header) in Fig 2 is the tree with root `machine-generated
indices; READ ONLY`.  Headers are not added by default.

**Fixing the broken links in your org files means rewriting your org files.
Please be ready to restore from backups if the script malfunctions**  It's possible to
do a dry run and preview how a file will be rewritten.

