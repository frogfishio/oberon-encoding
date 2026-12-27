# @oberon/encoding

Bytes as text and back: hexadecimal, Base64, and Base64Url without padding. For Oberon-07z, with only the standard library.

```oberon
MODULE Main;
(* Bytes as text in three ways, and text from outside that may be wrong. *)
IMPORT Encoding.Strings, IO, IO.Console, Text;

PROCEDURE Print(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = IO.Ok)
END Print;

PROCEDURE Read(text: STRING);
VAR data: BYTES; status, at: INTEGER;
BEGIN
  status := Strings.FromBase64(text, data, at);
  IF status = Strings.Ok THEN Print(text + " has " + Text.FromInt(LEN(data)) + " bytes: " + Strings.ToHex(data))
  ELSE Print(text + ", character " + Text.FromInt(at) + ": " + Strings.Describe(status)) END
END Read;

PROCEDURE main(): INTEGER;
VAR data: BYTES;
BEGIN
  data := BYTES("any bytes >>?"::bytes);
  Print(Strings.ToHex(data)); Print(Strings.ToBase64(data)); Print(Strings.ToBase64Url(data));
  Read("aGVsbG8="); Read("aGVs bG8="); Read("aGVsbG8")
RETURN 0
END main;
END Main.
```

It prints:

```text
616e79206279746573203e3e3f
YW55IGJ5dGVzID4+Pw==
YW55IGJ5dGVzID4-Pw
aGVsbG8= has 5 bytes: 68656c6c6f
aGVs bG8=, character 4: a character that this encoding does not use
aGVsbG8, character 7: the end is missing
```

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new letters
cd letters
gritpack add @oberon/encoding '=1.0.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Then put the program above in `src/main.ob` and run it with `oberon run`. The library itself needs the standard library, and nothing else.

The library works from Oberon 1.2.0 on. `Encoding.Strings` is up to three times faster with 1.3.0, see [Speed](#speed).

If you also use `@oberon/decimal`, which has a module `Strings` too, give one of them another name. Else the compiler says
`duplicate import Strings`:

```text
IMPORT Encoded := Encoding.Strings, Decimal.Strings;
```

## Whole values: `Encoding.Strings`

| Call | What it does |
| --- | --- |
| `ToHex(data)`, `ToBase64(data)`, `ToBase64Url(data)` | the text for a value of type `BYTES` |
| `FromHex(text, data, errorAt)` | the bytes of a text. The result is a status. |
| `FromBase64(text, data, errorAt)`, `FromBase64Url(text, data, errorAt)` | the same for the other two |
| `Describe(status)` | a status in words |

An array of bytes, such as a digest, becomes a value with `BYTES(digest)`: `Strings.ToHex(BYTES(digest))`.

If the status is not `Ok`, `data` is what it was before, and `errorAt` is the place in the text, counted from 0. After `Ok`
it is -1.

## Your own arrays: `Encoding.Hex`, `Encoding.Base64`, `Encoding.Base64Url`

These allocate nothing and work with `--heap none`. All three have the same two calls. They read a part of `src`, write to the start of
`dst`, and put the number of bytes in `written`:

```text
status := Base64.Encode(src, part, dst, written);
status := Base64.Decode(src, part, dst, written, errorAt);
```

**The part** is a `Bytes.Range` of the standard library: `start` is the index of its first byte and `count` the number of its bytes. A new
one starts at 0, so for the first `n` bytes of an array one line is enough:

```oberon
MODULE Main;
(* A digest as hexadecimal digits, without a heap, and a part of them back. *)
IMPORT Bytes, Encoding, Encoding.Hex;

PROCEDURE main(): INTEGER;
VAR digest: ARRAY 32 OF BYTE; line: ARRAY 80 OF BYTE; part: Bytes.Range; n, at: INTEGER;
BEGIN
  digest[0] := 171;
  part.count := LEN(digest);                      (* all of it *)
  ASSERT(Hex.Encode(digest, part, line, n) = Encoding.Ok);
  part.start := 2; part.count := n - 2;           (* the text without its first two digits *)
  ASSERT(Hex.Decode(line, part, digest, n, at) = Encoding.Ok)
RETURN 0
END main;
END Main.
```

What is behind the result in `dst` stays as it was; there is no zero at the end. If the status is not `Ok`, `dst` and `written` have not
changed. `errorAt` is an index in `src`, not in the part.

The text needs this much room for `n` bytes:

| Encoding | Bytes |
| --- | --- |
| Hex | `2 * n` |
| Base64 | `(n + 2) DIV 3 * 4` |
| Base64Url | `(4 * n + 2) DIV 3` |

`src` and `dst` may be the same array. `Encode` then needs a part that starts at 0. Two arrays that overlap in another way must not be used.
`written` and `errorAt` must be two variables.

## What is accepted

- **Hex:** writes small letters and reads both small and capital ones.
- **Base64:** the alphabet that ends in `+/`, always with its `=`.
- **Base64Url:** the alphabet that ends in `-_`, never with `=`. It is the one for addresses and tokens.
- **Nothing else.** No blanks or line breaks, and no mixing of the alphabets. For Base64 in lines, as in e-mail, use
  `@oberon/mime`, which is not published yet.
- **One text for each value.** Unused bits in the last digit must be zero, so nobody can write the same bytes in two ways.

## Statuses

They are in the module `Encoding`, and in `Encoding.Strings` under the same names, so one import is enough.

| Status | Meaning | `errorAt` |
| --- | --- | --- |
| `Ok` | done | -1 |
| `InvalidRange` | the part is not inside the array | -1 |
| `NoSpace` | `dst` is too small. Try again with a larger one. | -1 |
| `InvalidDigit` | a character that this encoding does not use | that character |
| `Incomplete` | a digit or `=` is missing at the end | the end |
| `InvalidPadding` | a `=` in the wrong place, or something after the end | the first character that is wrong |
| `NonCanonical` | the last digit has bits that belong to no byte | that digit |

`errorAt` is the place of the first thing that is wrong. A wrong text is reported before a lack of room.

## Limits

- There is no limit on the length but memory.
- `Encoding.Strings` needs a heap.
- The time depends on the bytes. If somebody can measure your program closely, that can tell a little about a secret key.
- [LIMITS.md](LIMITS.md) names every number in the code that could be a limit, and why it has its value.

## Speed

Megabytes of plain bytes in a second, for 1 MB at a time:

| | From an array | `BYTES`, `STRING`, Oberon 1.3.0 | `BYTES`, `STRING`, Oberon 1.2.0 |
| --- | --- | --- | --- |
| Base64, encode | 160 to 230 | 30 to 45 | 22 to 23 |
| Base64, decode | 95 to 120 | 60 to 85 | 23 to 28 |
| Hex, encode | 185 to 240 | 35 to 45 | 22 to 25 |
| Hex, decode | 75 to 95 | 47 to 62 | 17 to 18 |

Measured with `-O` on an Intel Core i9-9980HK under Linux, while other programs used the machine too. `BYTES` and `STRING` have to be
put together from pieces, so take the modules for arrays if you have much data.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-encoding.git
cd oberon-encoding
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## What was checked

- 300 files of seeded bytes, 7.6 MB, against `openssl base64` and `od`, in both directions, with every result the same. The examples of
  RFC 4648 are stored in `tests/oracle/src/Cases.ob`.
- A second implementation on 10,000 values and 40,000 damaged texts: the same results, statuses and places. Each run of
  the tests does 300 values and 1200 texts.

The tests were run on macOS arm64 and Linux x86-64, with Oberon 1.2.0 and, on Linux, 1.3.0 too.

## Licence

MIT, see [LICENSE](LICENSE).
