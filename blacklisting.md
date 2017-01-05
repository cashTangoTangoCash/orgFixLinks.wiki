[up](basicScriptFeatures)

# Blacklisting

Most users will have some org files that they do not want rewritten/changed by
orgFixLinks.py.  Also, some links in org files will not be repairable by
orgFixLinks.py.  The script currently has features to support these needs.

## state of development
The code was written pretty quickly.  It seems to work...?

## blacklisting: files not to spider

Spidering a file in this context means rewriting it, and thereby reading its
outward links and adding those links to a list of more files to rewrite.

The script offers two ways to accomplish this:

1.  The list blacklistFolderBasenamesForFilesToSpider (in the Python code itself)
should be a list of folder names, such as:

`['env','venv']`

The following would be blacklisted:

`/home/username/folder1/env/folder2/orgFile1.org
/home/username/venv/folder1/folder2/orgFile1.org`


2.  The configuration file .OFLDoNotSpider

Example configuration file contents:

> \# this is a comment

> /home/userName/Documents/Computer/Software/OrgModeNotes/MyOrgModeScripts/OrgModeFileCrawler/contributeToWorgNotes/worg

> /home/userName/Documents/Computer/Software/OrgModeNotes/MyOrgModeScripts/OrgModeFileCrawler/20160720TestFile.org

> \# /home/userName/Documents/Computer

> \# /home/userName/Documents

Each line is interpreted using glob.glob:
see [a PyMOTW article](https://pymotw.com/2/glob/).  Therefore each line results
in a list of matching files/folders on disk.

A blacklisting folder will eliminate a file that starts with the same path:

`/home/username/folder1`

will blacklist

`/home/username/folder1/folder2/file2.org
/home/username/folder1/folder3/file3.org`
etc

## blacklisting for link repair

This works in the same way as files not to spider.  This will blacklist in two ways:

1. files/folders not to repair links to
2. files/folders not to use for repairing links

Instead of the list blacklistFolderBasenamesForFilesToSpider, it's
blacklistFolderBasenamesForLinksToRepair.

Instead of the configuration file .OFLDoNotSpider, it's .OFLDoNotRepairLink

