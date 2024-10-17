## Important Links

- [84 spec](https://corewar.co.uk/standards/cwg.txt)
- [94 spec + reference implementation](http://www.koth.org/info/icws94.html)
- [Book: The Armchair Universe: an exploration of computer worlds](https://annas-archive.org/slow_download/69d6885f90c0cdecdb6f73eb2fa75774/0/2)
- [94 spec guide](https://vyznev.net/corewar/guide.html)
- [Krieg der Kerne: Handbuch für Einsteiger](https://corewar.co.uk/zapf/Handbuch.pdf)

# Guide

## Instructions

An instruction looks like the following:

> MOV.AB @-2, #3

It is made up of the following parts:

- Opcode (e.g. `MOV`): The instruction name.
- Modifier (e.g. `AB`): Modifies the instruction by specifying which operands it works on.
- Source field (e.g. `@-2` and destination field (e.g. `#3`):
  - Each made up of an address mode (like `@` or `#`) followed by a number.
  - The comma separator is necessary!

## Address modes

Each instruction can have an address mode for each of its fields.
The following is a list of all possible address modes:

- `$` - direct addressing

WIP