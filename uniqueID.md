[up](programmingNotes.md)

# scheme of a unique ID inside each org file

The script inserts a 'unique ID' inside each org file that it operates on; see
line after `* status` in [Fig 2](whyOrgFixLinks.md).  The idea is that a link to
an org file can still be repaired via identifying the file by the unique ID
inside it, even if the file is renamed and relocated.  A unique ID is formed
from a timestamp and several random integers.

A record of unique IDs is kept in two places (redundant): [a SQLite database](whySQLite.md)
and [the machine-generated header](header.md).

## problems with current scheme v.9

* user can edit file so as to delete or change the unique ID, thus breaking the
  system
  
* user can copy files such that multiple files have the same unique ID, thus
  breaking the system.  v.9 will raise error and give up on processing a file.

## more that could be done (TODO)

* replace current scheme in v.9 with a smarter scheme such as used by git

* timestamp in unique ID has to do with when file is processed by orgFixLinks,
  rather than a property of the org file being processed.  not very 'unique' to
  file being processed?
