[up](basicScriptFeatures)

# a machine-generated header added to every org file

See [figure 2 in this](whyOrgFixLinks)

When an org file is rewritten by orgFixLinks.py, in addition to adding a unique
ID and fixing links, a machine-generated header is generated and added.  The
header is not added by default, [it must be enabled when running orgFixLinks.py](addHeader).

The header provides an index of links.

Each link to an org file will be followed by a line containing
its [unique ID](uniqueID) if available.  This provides redundant storage of
unique ID in addition to storage in [SQLite database](whySQLite).
