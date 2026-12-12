APC 1.1 - ISO 7185 Standard Pascal compiler for MSX-DOS
========================================================
\
APC compiles a Standard Pascal (ISO/IEC 7185:1990, level 1, that
is with conformant array parameters) program into M80 assembler
source.  The standard procedures and functions are in the library
PASLIB.REL; L80 links only the modules the program needs (/S).

# Requirements: #
MSX1, MSX-DOS 1, 64KB RAM, M80.COM and L80.COM.
# Files #
```
  APC.COM     compiler, pass 1 (syntax and semantics)
  APC2.OVL    compiler, pass 2 (code generator, loaded by APC.COM)
  APC.ERR     error messages
  PASLIB.REL  runtime library (search library for L80)
  CLIB.REL    C89 library routines that Standard Pascal does not have
              (rand, qsort, atoi, time, remove ...; see CLIB.TXT)
  CLIB.TXT    CLIB.REL and the directive external
  *.PAS       sample programs
```
## Sample programs ##
```
  HELLO.PAS   writes a greeting
  SIEVE.PAS   sieve of Eratosthenes: the primes below 2000
  QUEENS.PAS  the eight queens problem (N. Wirth)
  TCOPY.PAS   copies a text file and counts its lines and characters
              (A>TCOPY OLD.TXT NEW.TXT)
  CONFARR.PAS conformant array parameters (level 1): sorting arrays
              of any size and index range, a matrix product for 2x2
              and 3x3 matrices, passing a row m[i] on, and string
              constants passed to a packed array of char
  CDEMO.PAS   C library routines (CLIB.REL, PASLIB.REL): date and time,
              qsort, rand, atoi, toupper, strlen, tan
              (A>L80 CDEMO,CLIB/S,PASLIB/S,CDEMO/N/E)
```
# Compiling and linking #
```
  A>APC HELLO                      HELLO.PAS -> HELLO.MAC
  A>M80 =HELLO                     HELLO.MAC -> HELLO.REL
  A>L80 HELLO,PASLIB/S,HELLO/N/E   HELLO.REL -> HELLO.COM
  A>HELLO

  APC [-R] [-Tdir] [-o out.MAC] file[.PAS]
    -R      no range checks (same as {$R-} at the start)
    -Tdir   drive / directory of the temporary files APC$1.TMP and
            APC$2.TMP, e.g. -TB:
    -o      name of the output file (default: source name .MAC)

  APC.COM, APC2.OVL and APC.ERR are searched in the current drive
  and in drive A:.
```
# Implementation #
```
  integer     16 bits, maxint = 32767
  real        IEEE 754 double precision (8 bytes, about 15 digits)
  char        8 bit character set
  set         elements 0..255 (set of char is allowed)
  identifiers significant up to 64 characters
  strings     up to 255 characters
```
  conformant array parameters (level 1), e.g.
```
    procedure p(var a: array[lo..hi: integer] of real);
```
  Value conformant arrays are copied onto the stack at procedure
  entry.  An actual array whose index bounds lie outside the index
  type of the schema, or an index outside lo..hi, is a runtime error
  (value out of range).
\
  write default field widths: integer 7, real 22, boolean 5, char 1.
  Reals are written in the form d.ddde+dd.
\
  Range checks (subranges, array indexes, case selector, set elements,
  nil pointers) are on by default.  {$R-} switches them off and {$R+}
  on again.  Integer overflow is not detected.
\
  The directive external declares a C routine (C calling convention
  of ACC; CLIB.REL and the C routines of PASLIB.REL), e.g.
```
    function pow(x, y: real): real; external;
```
  String constants end with a byte 0 (C strings).  See CLIB.TXT.

## Files ##
  The standard files input and output are the console.  Other file
  variables that appear in the program heading are bound to the
  command line arguments in order, e.g.
```
    program tcopy(output, src, dst);     A>TCOPY OLD.TXT NEW.TXT
```
  If an argument is missing, the name of the variable is used as the
  file name.  Other file variables are temporary files (PASTMPnn.$$$)
  that are deleted when the block is left.
  Text files use CR LF line ends; ^Z or the physical end ends the file.

## Runtime errors ##
  print "Runtime error: <message>" and return to MSX-DOS.  Examples:
  value out of range, nil pointer, division by zero, heap overflow,
  stack overflow, read beyond end of file, file not found.

## Limits of the compiler (64KB MSX) ##
  About 450 global variables, or 140 procedures, or 100 procedures and
  100 variables at the same time (the symbols of a procedure are freed
  when its body has been compiled).  Expressions may be nested about
  20 levels deep.
