"Back to Programming Documentation Index":https://github.com/David-SWUSA-RISCOS/YASDOE/wiki/Programmer-Documentation

h1. 68K Program Executable File Format:

The 68K program binary format used by YASDOE is the same as that used by the Atari TOS GEMDOS (Atari ST series Programs).  This is a fairly simple format, that begins with a header that describes the section start and sizes.  Defined in C it takes the form:

bc.. typedef struct
{
   UINT16  startcode;      /* Short branch to programs entry point.
                            * Required to be 0x601a. */

   LONG  codelen;          /* Length of CODE (TEXT) seg */
   LONG  datalen;          /* Length of DATA seg        */
   LONG  bsslen;           /* Length of BSS segment     */
   LONG  symlen;           /* Length of symbol table    */

   LONG  res1;             /* Reserved                  */

   LONG  progflags;        /* Prog flags                */
   UINT16  relflag;        /* 0 = has Relocation info   */
} PH;

.p The code starts after this header and the size includes this header.  The data segment immediately follows the code segment in the file.

We do not use the Symbol table at all, so it is ignored if present.

The relocation table if pressent is a series of byte values to next relocation, with certain rules.  For more on the reloation info see: "TOS.HYP : The Program Format":http://toshyp.atari.org/en/005005.html

The meanings of the flags are mostly as with the TOS based systems:
| BIT NUM | MEANING OF BIT |
|00| FastLoad, do not clear the stack.
|01| We ignore, originally able to run in "Fast RAM".
|04-07| Protection Bits, same as on TOS based Systems.
|08-0B| Reserved in TOS, not yet used in YASDOE.
|0C| Shared Code, if set the code segment may be reused for multiple instances of program.
|0E-1B| Reserved on TOS, will be used for Libraries in YASDOE (set to 0 for programs).
|1C-1F| TOS uses for TPA size, we ignore.