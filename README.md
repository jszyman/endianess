# endianess

This program demonstrates byte ordering (endianness). It takes four sample
integer values and converts each into four bytes, extracting the least
significant byte first. It then prints those converted bytes alongside the
bytes obtained by viewing the input buffer directly as a byte array. Comparing
the two shows how the machine's native byte order relates to the program's
explicit conversion.

Build and run with:

```sh
make
./main.exe
```
