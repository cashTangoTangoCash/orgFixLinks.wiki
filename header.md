# a machine-generated header added to every org file

See [figure 2](whyOrgFixLinks.md)

When an org file is rewritten by orgFixLinks.py, in addition to fixing links, a
machine-generated header is generated and added.

The header provides an index of links.

Each link to an org file will be followed by a line containing
its [unique ID](uniqueID.md) if available.  This provides redundant storage of
unique ID in addition to storage in [SQLite database](whySQLite.md).
