h1. CoreDOS:

YASDOE implements a filesystem access Operating System that is loaded early and provides its own interface, separate from that of the ToolSets and Libraries.  This File I/O Operating System allows for some Libraries and ToolSets to be loaded from Disk even before any ToolSet otherwise provides access to files.  In YASDOE we call this layer CoreDOS, and it provides an MLI interface that is nearly identical to that of ProDOS 16 (even on the 680x0 versions).



---
h2. The MLI:



---
h2. FileSystem Support:



---
h2. Extending CoreDOS: