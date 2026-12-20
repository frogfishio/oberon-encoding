# @oberon/encoding

Bounded hexadecimal, standard Base64 and unpadded Base64Url for Oberon-07z. The codecs
use caller-owned byte arrays, constant auxiliary space and no heap, host
services or dependencies.

## Public API

Import the statuses and the codecs you need.

```oberon
IMPORT E := Encoding, H := Encoding.Hex, B := Encoding.Base64, U := Encoding.Base64Url;
```

All three codecs export these procedures.

```oberon
PROCEDURE Encode*(src: ARRAY OF BYTE; used: INTEGER;
                  VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
PROCEDURE Decode*(src: ARRAY OF BYTE; used: INTEGER;
                  VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
```

Read only the first `used` bytes of `src`. On `E.Ok`, replace `written` with the
output byte count and write that prefix of `dst`. Leave any tail intact.
There is no terminator. Zero input bytes produce zero output bytes.
On failure preserve **all** of `dst` and the previous `written`.
The destination can be the same array as the source. Encoding expands
backwards and decoding contracts forwards. Otherwise use disjoint storage.
Keep the two scalar outputs distinct. The procedures retain nothing and
have no shared mutable state. Time is linear in the live input size.

For example, encode the bytes of a message, retry a short decode with a
larger destination, or reuse the same array and count.

```oberon
status := B.Encode(message, size, wire, n);
IF status = E.Ok THEN
  status := B.Decode(wire, n, small, count, at);
  IF status = E.NoSpace THEN
    status := B.Decode(wire, n, large, count, at)
  END
END
```

```oberon
status := H.Encode(buffer, n, buffer, n);
IF status = E.Ok THEN status := H.Decode(buffer, n, buffer, n, at) END
```

## Format and failures

Hexadecimal output is lowercase. Accept upper or lowercase input, two
digits per byte. Base64 uses the standard alphabet ending in `+/`, with
mandatory `=` padding for partial groups. Reject whitespace, URL-safe
substitutions, data following padding and nonzero unused bits. The required
encoded size is twice the input length for hex and four bytes per group of
up to three input bytes for Base64.

Base64Url uses `-_` in place of `+/`, and omits padding. It rejects
`=`, `+`, `/`, lengths congruent to one modulo four, and nonzero unused
bits. An `=` reports InvalidPadding; `+` and `/` report InvalidDigit at the
offending byte. For an input of `n` bytes the output length is four times
`n DIV 3`, plus zero for remainder zero, two for remainder one, or three
for remainder two. For example, bytes FB FF encode as `-_8`.

Decoding checks the range, validates input, then checks output capacity.
It always sets `errorAt`, a zero-based byte index or boundary in `src`.
The `Encoding` module owns these statuses.

| Status | Meaning | errorAt |
|---|---|---|
| Ok | Output committed | -1 |
| InvalidRange | Count outside 0 through LEN(src) | -1 |
| NoSpace | Retry with more destination capacity | -1 |
| InvalidDigit | Byte outside the alphabet | Offending byte |
| Incomplete | Missing digit or padding | used |
| InvalidPadding | Misplaced padding, expected second pad or unexpected trailing byte | First violation |
| NonCanonical | Nonzero unused low bits in final sextet | Last digit before padding, or final URL digit |

## Consumer example

The package is MIT licensed and has no dependencies. For a package available
on the public registry, create this manifest in an empty directory:

```toml
[package]
name = "@oberon/encoding-demo"
version = "0.1.0"
dialect = "oberon/07z"
encoding = "source/utf8"
files = ["src/**"]
```

Run `gritpack add @oberon/encoding '=0.1.0'` and `gritpack verify`. Save
this as `src/Main.ob`:

```oberon
MODULE Main;
IMPORT E := Encoding, U := Encoding.Base64Url;

PROCEDURE main(): INTEGER;
VAR data: ARRAY 2 OF BYTE; wire: ARRAY 3 OF BYTE;
    short: ARRAY 1 OF BYTE; decoded: ARRAY 2 OF BYTE;
    n, count, at, status, result: INTEGER;
BEGIN
  result := 0; data[0] := 251; data[1] := 255;
  status := U.Encode(data, 2, wire, n);
  IF (status # E.Ok) OR (n # 3) OR (wire[0] # 45) OR
     (wire[1] # 95) OR (wire[2] # 56) THEN result := 1
  ELSE
    count := 99; short[0] := 17;
    status := U.Decode(wire, n, short, count, at);
    IF (status # E.NoSpace) OR (count # 99) OR (short[0] # 17) THEN result := 2
    ELSE
      status := U.Decode(wire, n, decoded, count, at);
      IF (status # E.Ok) OR (at # -1) OR (count # 2) OR
         (decoded[0] # 251) OR (decoded[1] # 255) THEN result := 3 END
    END
  END;
  RETURN result
END main;
END Main.
```

Build with `oberon build . -O --heap none -o demo` and run `./demo`.
Success is silent with exit zero. Keep the generated lock; restore with
`gritpack sync --frozen` and run `gritpack verify`.

## Verification

Use Bosun 0.1.9+build-650, Gritpack 1.2.91+build-1356, Linux coreutils,
awk, grep, sed, and Oberon 1.0.0+build-371 on Linux x86-64. The compiler
SHA-256 is `1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`.
Run each invocation in a fresh absolute scratch directory and use one gate
unit per invocation on Victus.

```sh
bosun list --json
bosun check
bosun test compiler="$(command -v oberon)" scratch="$(mktemp -d)" profile=debug
bosun mutate compiler="$(command -v oberon)" scratch="$(mktemp -d)" profile=debug fault=bits
```

Repeat test and mutations for `optimized`, `heap-free`, and
`debug-heap-free`. Mutations `bits` and `short` must reach client exits 41
and 42 respectively between passing tests. Check the actual client exit; a
build failure is not detection. Source checkout evidence includes the former
Python runner and its test inputs. Base32 and percent encoding remain future
work.

### Local staged hub

For a separately prepared local hub, append `--hub "$hub" --ca "$ca"` to
both `gritpack add` and `gritpack sync --frozen`. Set `hub` to the local hub
address and `ca` to its CA file. These local checks do not establish public
registry availability.

### Staged installation check

From a source checkout, run `bosun check` to create `.bosun/encoding.capsule`.
With a read-only loopback hub already serving that capsule and a CA file,
choose an existing fresh absolute scratch directory, an absolute compiler path
and an absolute CA path. Set `hub` to `127.0.0.1:PORT`; `path` must contain
Gritpack and required system tools. Run each command as a separate Victus gate
unit with the same arguments and scratch directory:

```sh
bosun install compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
bosun restore compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"
```

Install creates a consumer and checks the README example. Restore copies its
lock into a separate fresh consumer and repeats the check with empty caches.
Both compare the capsule digest with the lock and installed files with the
checkout. Restore cannot reuse the scratch directory a second time. The hub is
prepared separately; these tasks do not publish.

