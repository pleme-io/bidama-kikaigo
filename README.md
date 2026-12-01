# bidama-kikaigo

kikaigo (機械語): machine code — x86-64 instructions as values, encoded to the bytes the CPU runs and printed as the AT&T text an assembler reads, held byte-identical to llvm-mc by an oracle over every register pair and immediate edge (`docs/PURE-BLUE.md` B2)

kikaigo (機械語): a blue bidama: machine code — x86-64 instructions as values, encoded to the bytes the CPU runs and printed as the AT&T text an assembler reads, held byte-identical to llvm-mc by an oracle over every register pair and immediate edge (`docs/PURE-BLUE.md` B2)

## Use

In a project's Bluefile:

```
source("bidama-kikaigo", "github:pleme-io/bidama-kikaigo", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kikaigo", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kikaigo/kikaigo.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kikaigo` with its history.
