---
title: Block
permalink: /Block/
---

The term block is used in a couple of different contexts with TSK.

Data Unit
=========

Block is the term used in the [HFS](/HFS "wikilink") file systems to refer to a grouping of consecutive [sectors](/sectors "wikilink"). Sectors are typically 512-bytes each and it is more efficient for a file system to allocate and use multiple sectors at a time. Each file system uses a different term for the resulting group. [TSK](/TSK "wikilink") uses the term [data unit](/data_unit "wikilink") to refer to the grouping.

Block is also used in the [ExtX](/ExtX "wikilink") and [UFS](/UFS "wikilink") file systems to refer to a grouping of [fragments](/fragments "wikilink"). These file systems group sectors into fragments and fragments into blocks. However, blocks are not given unique addresses. Their address is the address of the first fragment in the block.

Data Unit Layer Command Line Tools
==================================

The command line tools in TSK are organized into layers. The data unit layer tools start with 'blk', which is short for block. See the [TSK Tool Overview](/TSK_Tool_Overview "wikilink") for more details on the tool layers.