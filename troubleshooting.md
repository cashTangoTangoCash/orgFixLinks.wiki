[up](home)

First, [run orgFixLinksTests.py](testOrgFixLinks).  If this script reports
any failure, orgFixLinks.py must be debugged, and ideally the bug is added to
orgFixLinksTests.py.

Most of the problems [the original developer](origDevBackground) has had with
this script have been programming errors.  There seems to be little a user can
do without knowledge of Python, SQLite, etc.

The use of regular expressions in the script has been problematic.

As the script spiders many diverse org files, unanticipated bugs appear with
regularity.  Each one is often not hard to fix, and the script improves.  Open
source software is ideal for this situation.
