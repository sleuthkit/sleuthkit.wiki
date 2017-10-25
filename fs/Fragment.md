---
title: Fragment
permalink: /Fragment/
---

Fragment is the term used in the [ExtX](/ExtX "wikilink") and [UFS](/UFS "wikilink") file systems to refer to a grouping of consecutive [sectors](/sectors "wikilink"). Sectors are typically 512-bytes each and it is more efficient for a file system to allocate and use multiple sectors at a time. Each file system uses a different term for the resulting group. [TSK](/TSK "wikilink") uses the term [data unit](/data_unit "wikilink") to refer to the grouping.

These file systems will also group consecutive fragments into [blocks](/block "wikilink"), but block addresses are equal to the fragment addresses.

Note that while ExtX file systems support fragments and blocks, they typically are equal sizes (meaning that 1 block is equal to 1 fragment).