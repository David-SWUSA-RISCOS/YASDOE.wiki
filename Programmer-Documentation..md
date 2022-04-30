The API and ABI of YASDOE is intended to be easy to program for and with.  To this extent the calling convention for system calls and libraries are the same and are very simple in nature, the executable and library formats are very simple, and the API is fairly easy to understand.

YASDOE is infinitely extendable, both by adding new libraries as well as being able to override existing calls (even on a per task or task instance basis).  There are a few rules to follow, though nothing too difficult to work with if you are familiar with other Operating Systems designed for Desktop Computing.

* Binary Format 68K:
* Binary Format ARM:
* Library Format 68K:
* Library Format ARM:
* Calling Conventions:
* The 680x0 Emulation Layer.
* The MicroKernel:
..* Using Libraries:
..* Memory Allocation:
..* Memory Mapping:
..* Creating and managing Tasks:
..* Services:
..* Lists, Lists, and Lists:
..* Low Level Messages:
..* SWIs:
..* Interrupts:
..* Privileged Operation:
..* CoreCLI:
* The DOS (Device Operating System):
.. * Device Types:
.. * Devices Accessed as Files:
.. * Filesystem Support:
* Filesystems:
..* How Filesystems are Implemented:
..* Image Filing Systems:
..* YASFS and YFS:
..* Other FS Tricks:
..* Filesystem CLI Commands:
* Device Drivers, another kind of Library:
..* Implementing drivers in general:
..* Explicit address memory requests:
..* Interrupt Handling:
..* Other Resource Management:
..* Implementing a DOS File Access Device Interface:
* The Graphics System:
..* A tale of three combined systems:
..* Basic Drawing Operations:
..* Raster Graphics operations:
..* Extended Vector Drawing Operations:
..* Clipping:
..* CLI Commands for the Graphics System:
* The Font Manager:
..* Vector to the Core:
..* We Support Bitmaps for Compatibility:
..* Simplifying and Improving on Antialiasing of Fonts:
* The Window Manager, core of all UIs on YASDOE:
..* Basic Concepts:
..* Working with Templates for Windows and Menus.
..* Sprites / Bitmap Icons.
..* Working With Windows.
..* Handling Events, more ways than one.
..* Window Manager Service Calls.
..* Methods Of Clipping (windows need not be rectangles):
..* Messages, messages, and messages:
..* Drag And Drop is everywhere:
..* The Clipboard is Different and Easier:
..* Themes, locations and bitmaps:
..* Window Manager related CLI Commands:
* The Desktop Filer:
..* Filer services:
..* Filer Messages:
..* The Filer and Drag and Drop.
..* Filer CLI Commands:
*Sound System, very versatile, very easy to work with:
..* Sound Basics:
..* Builtin Waveform Creation:
..* The Sound Buffers and Mixing:
..* Setting a rate:
..* About getting Sound input, more buffers:
..* Sound related CLI Commands:
* **TODO**, Finish index, link in documents for each section: