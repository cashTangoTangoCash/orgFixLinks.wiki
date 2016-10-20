[up](home.md)

# Why orgFixLinks?

## Short answer

[I](origDevBackground.md) got sick of broken links in .org files
(<http://orgmode.org/>), was not finding a solution online
(<http://emacs.stackexchange.com/questions/5389/correcting-and-maintaining-org-mode-hyperlinks)>,
and have been trying to learn Python.  Kill two birds with one stone, right?

This is a case of an [amateur](origDevBackground.md) scratching an itch.

This script aspires to belong in this category: <http://orgmode.org/worg/org-tools/>

Fixing the broken links in your org files means rewriting your org files.
Better be ready to restore from backups if the script goofs.  It's possible to
do a dry run and preview how a file will be rewritten.

## Long answer

[I](origDevBackground.md) wrote over *800 org files*, which reside on my local
disk.  Spending more time making notes than actually doing something.

Before this script, a raw printout of a typical file from my collection looked like:

![Fig 1: a typical org file, before processing](2016-10-16_12-12-08TypicalBeforeOrgFile.jpg)

Like those colors?  [See this](http://emacs.stackexchange.com/questions/15120/how-do-i-install-solarized-theme)

The above example has one web link, one link to an org file, and two links to
non org files.  For more on links in org mode,
see <http://orgmode.org/manual/Hyperlinks.html#Hyperlinks>.

[I](origDevBackground.md) have much longer org files, but they are not much more
complicated.  [I](origDevBackground.md) have not taken an interest in org mode
features beyond a simple outline, links to websites and local files, and
inserting timestamps.  [I](origDevBackground.md) use org files to take (too)
many simple notes on things that interest me.

Eventually, links to local files started to break.  Fixing links was boring and
time-consuming.

What broke links to local files?  [I](origDevBackground.md) constantly think of
better filenames.  [I](origDevBackground.md) constantly reorganize/rename
folders.  [I](origDevBackground.md) almost never delete a file, because each one
typically represents a thing [I](origDevBackground.md) want to make notes about.

After manually fixing broken links for months/years, [I](origDevBackground.md)
got sick of it and wanted it done via computer automation.

[I](origDevBackground.md) didn't try very hard to find a solution to this online
because it seemed like a good practice problem for python scripting.

*The goals of this script:*

1.  repair links inside org files to files on local disk

2.  add a [header](header.md) to each org file consisting of a list of incoming links, outgoing
    links, and tags

Tags in org mode: <http://orgmode.org/manual/Tags.html>

After the script operates on an org file, it looks like:

![Fig 2: a typical org file, after processing](2016-10-16_12-11-03TypicalAfterOrgFile.jpg)

The [header](header.md) in Fig 2 is the tree with root `machine-generated
indices; READ ONLY`.

**Fixing the broken links in your org files means rewriting your org files.
Better be ready to restore from backups if the script goofs.**  It's possible to
do a dry run and preview how a file will be rewritten.

