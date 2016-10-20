[up](programmingNotes.md)

# SQLite database

[why the sqlite database](whySQLite.md)?

The script still works if the database is lost.

**If the database is corrupted, it should be deleted.**  It would be apparent
from error messages that something is wrong with the database.  Corruption here
refers to inconsistent data in the database.

## examining database with sqlite3 command line tool

select * from myOrgFiles as A join filenameAPsOrg as B on A.filenameAP_id=B.id;

select * from myNonOrgFiles as A join filenameAPsNonOrg as B on A.filenameAP_id=B.id;

## references

* <http://zetcode.com/db/sqlite/>

## more to do (TODO):

* instead of having a backup copy of database, roll back database using sqlite commands

* log what is sent to sqlite

current code reverts database to state before script was run
