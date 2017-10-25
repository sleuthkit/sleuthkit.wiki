---
title: Cluster
permalink: /Cluster/
---

Cluster is the term used in the [FAT](/FAT "wikilink") and [NTFS](/NTFS "wikilink") file systems to refer to a grouping of consecutive [sectors](/sectors "wikilink"). Sectors are typically 512-bytes each and it is more efficient for a file system to allocate and use multiple sectors at a time. Each file system uses a different term for the resulting group. [TSK](/TSK "wikilink") uses the term [data unit](/data_unit "wikilink") to refer to the grouping.

See the [FAT Implementation Notes](/FAT_Implementation_Notes "wikilink") for a description of why TSK uses sector and not cluster addresses when dealing with FAT file systems.