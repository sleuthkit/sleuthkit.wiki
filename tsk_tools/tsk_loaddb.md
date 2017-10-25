---
title: Tsk loaddb
permalink: /Tsk_loaddb/
---

Back to [Help Documents](/Help_Documents "wikilink")

tsk_loaddb will save the image, volume, and file metadata to a SQLite database. The database can be used by other programs so that they can access information about the image without using all of the TSK methods.

There are multiple versions of the schema.

-   Version 1 was released with TSK 3.2. Its schema was never officially documented, but you can figure it out by looking at the CREATE statements in [tsk3/auto/auto_db.cpp](https://github.com/sleuthkit/sleuthkit/blob/sleuthkit-3.2/tsk3/auto/auto_db.cpp).
-   [SQLite Database v2 Schema](/SQLite_Database_v2_Schema "wikilink")
-   [SQLite Database v3 Schema](/SQLite_Database_v3_Schema "wikilink")
-   [SQLite Database v6 Schema](/SQLite_Database_v6_Schema "wikilink")

[Automatically Updated man Page](http://www.sleuthkit.org/sleuthkit/man/tsk_loaddb.html)