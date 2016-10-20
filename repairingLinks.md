[up](programmingNotes.md)

# repairing links in an org file

## detecting links in text of an org file

[Links](orgModeLinks.md) in text are detected via [regular expressions](regexNotes.md)

## define a broken link to a local file
Either the link target is missing, or the link target is a broken symlink.

Script v.9 replaces [symlinks](symlinks.md) with their targets, so all broken links become
links with missing targets.

## automatic methods used for repairing all links to local files (org and non-org)
### `LinkToLocalFile.attemptRepairViaBasenameMatchOnDisk`
Simple repair attempt: assume file was moved, but basename was unchanged.  Choose
the most recently-modified file with matching basename.  Basename means:

`/home/username/Documents/basename`

The Linux command line utility `find` is used to search for `basename`.  [I](origDevBackground.md)
assume this limits use of script to Linux (TODO).

### `LinkToLocalFile.attemptRepairUsingSymlinksTable`
The target of the broken link is a broken symlink.  Look
in [database](whySQLite.md) table symlinksOrg for a file that the broken symlink
pointed to before it became broken.

TODO need to devise a test of this repair method and add it to
AutomaticTests1.py.  One challenge is to come up with a broken link that will not
first be fixed by another automated repair method.

### `LinkToLocalFile.attemptRepairUsingTablePreviousFilenames`
If this broken link was repaired before, [database](whySQLite.md) table
previousFilenames should be able to connect it to the right file.

TODO need to devise a test of this repair method and add it to
AutomaticTests1.py.  One challenge is to come up with a broken link that will not
first be fixed by another automated repair method.

### `LinkToLocalFile.attemptRepairViaCheckDatabaseForNameMatch`
The idea is if the file can be found in [database](whySQLite.md) by name, the
database might have other data on this file so that finding it becomes more likely. 

### `LinkToLocalFile.attemptRepairViaPastUserRepairs`
[Past user repairs stored in csv file](userFixesLink.md) are queried.  Link is
either repaired based on past data, or repair attempts are canceled based on
past user choices.

### `LinkToLocalFile.attemptRepairViaInteractingWithUser`
[The last resort when automated repair attempts have failed](userFixesLink.md)

## automatic methods for repairing a link to another org file

### `LinkToOrgFile.repairByAddingMain`

Over time, [I](origDevBackground.md) came up with a naming scheme for org files:

`/home/username/ebay/ebay.org` would be renamed
`/home/username/ebay/ebayMain.org`

This method adds `Main` and sees if link is repaired.  For me, this only works
on older org files that predate my change in naming preference.

`LinkToOrgFile.attemptRepairByRemovingMain` is based on the same ideas.

### `LinkToOrgFile.attemptRepairViaUniqueIDFromHeaderAndBashFind`  

The broken link we are trying to fix is found in [header](header.md), along with
a unique ID.

Further assume that the basename of the missing file is still the same.

With list of files with same basename returned by bash find command, look inside
each one and check if unique ID matches unique ID from header.

### `LinkToOrgFile.attemptRepairViaUniqueIDFromDatabaseAndBashFind`  

Same as previous, but source of unique ID is [database](whySQLite.md) rather
than [header](header.md)

### `LinkToOrgFile.attemptRepairUsingUniqueIDFromHeaderAndDatabase`
Similar to `LinkToLocalFile.attemptRepairViaCheckDatabaseForNameMatch`, except
lookup is by unique ID from [header](header.md) rather than by filename.

### `LinkToOrgFile.attemptRepairByLookingInsideFilesForUniqueID`  
Repair a broken link by walking filesystem, opening files ending in .org and
looking inside for a desired unique ID.  Save time by only opening up files that
are not already in database.

Early on, idea of [a unique ID inside an org file](uniqueID.md) seemed like it
would accomplish [what I was trying to do](whyOrgFixLinks.md), so [I](origDevBackground.md) went with it.

## more that could be done (TODO)
	
The methods for fixing a link to a non-org file are pretty weak.  [I](origDevBackground.md) suspect
something like git is far superior, but have not studied it.

A major weakness of this script v.9 is the overly complicated code to process
links (TODO).  The following pseudocode gives an example of struggling to write
that part of the script.

![Struggling with pseudocode to sketch how to move through the outward links of an org file:](2016-10-17_15-40-09pseudocodeChunk.jpg)

It seems like the worst the script can do is fail to fix a link and/or waste time.
