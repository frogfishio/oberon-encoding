# Encoding for Oberon

Hexadecimal, standard Base64, unpadded Base64Url and Crockford Base32 for
128-bit identities, in Oberon. The codecs work on your own byte arrays, in
constant extra space, with no heap, host services or dependencies.

## Getting started

The commands below use a Unix shell. Gritpack shows you the
[Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/encoding '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
```

This program turns the 16 bytes of an operation identity into text, reads the
text back, and refuses it once a character is damaged. Put it in `src/main.ob`:

```oberon
MODULE Main;
IMPORT E := Encoding, Crockford := Encoding.Crockford, Hex := Encoding.Hex,
  Bytes, IO, Console := IO.Console, Text;

(* Print bytes that are known to be ASCII, after a label. *)
PROCEDURE Show(label: STRING; ascii: ARRAY OF BYTE);
VAR part: Bytes.Range; sent: INTEGER;
BEGIN
  ASSERT(Console.Print(label) = IO.Ok);
  ASSERT(Bytes.Prefix(ascii, LEN(ascii), part));
  ASSERT(Console.WriteAllRange(Console.Stdout, ascii, part, sent) = IO.Ok);
  ASSERT(Console.PrintLine("") = IO.Ok)
END Show;

PROCEDURE main(): INTEGER;
VAR id, back: ARRAY Crockford.ValueSize OF BYTE; text: ARRAY Crockford.TextSize OF BYTE;
    digits: ARRAY 32 OF BYTE; n, at: INTEGER;
BEGIN
  (* The identity of one operation: here the UUIDv7 example of RFC 9562. *)
  ASSERT(Hex.Decode("017f22e279b07cc398c4dc0c0c07398f"::bytes, 32, id, n, at) = E.Ok);

  ASSERT(Crockford.Encode(id, text, n) = E.Ok);
  Show("text  ", text);

  ASSERT(Crockford.Decode(text, back, n, at) = E.Ok);
  ASSERT(Hex.Encode(back, n, digits, n) = E.Ok);
  Show("value ", digits);

  (* Damage one character. The refusal leaves back as it was. *)
  text[7] := ORD("U");
  IF Crockford.Decode(text, back, n, at) # E.Ok THEN
    ASSERT(Console.PrintLine("refused at byte " + Text.FromInt(at)) = IO.Ok)
  END
RETURN 0 END main;
END Main.
```

`oberon run` prints:

```text
text  01FWHE4YDGFK1SHH6W1G60EECF
value 017f22e279b07cc398c4dc0c0c07398f
refused at byte 7
```

## Hex, Base64 and Base64Url

Import the statuses and the codecs you need.

```oberon
IMPORT E := Encoding, H := Encoding.Hex, B := Encoding.Base64, U := Encoding.Base64Url;
```

These three codecs export the same two procedures.

```oberon
PROCEDURE Encode*(src: ARRAY OF BYTE; used: INTEGER;
                  VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
PROCEDURE Decode*(src: ARRAY OF BYTE; used: INTEGER;
                  VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
```

They read only the first `used` bytes of `src`. On `E.Ok` the result is at the
start of `dst`, `written` is its length, and the rest of `dst` is as it was.
There is no terminator. Zero input bytes give zero output bytes.
**On failure all of `dst` and `written` stay as they were.**

`dst` may be the same array as `src`, starting at the same byte: encoding
expands backwards and decoding contracts forwards. Otherwise the two must not
overlap. Keep `written` and `errorAt` distinct variables. The procedures retain
nothing and share no state.

For example, retry a short decode with a larger destination, or reuse the same
array and count.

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

**Hex** writes lower case, two digits a byte, and reads either case.

**Base64** uses the standard alphabet ending in `+/`, with `=` padding for a
partial group. It refuses whitespace, the URL-safe characters, data after the
padding and nonzero unused bits. Its text is four bytes for each group of up to
three.

**Base64Url** has `-_` in place of `+/` and no padding. It refuses `=` with
InvalidPadding, `+` and `/` with InvalidDigit, a length that is one more than a
multiple of four, and nonzero unused bits. For `n` bytes the text has four times
`n DIV 3` characters, plus none, two or three for a remainder of zero, one or
two. Bytes FB FF become `-_8`.

## Crockford Base32

`Encoding.Crockford` writes one 128-bit value, such as an operation identity or
a UUID, as 26 characters of [Crockford's Base32](https://www.crockford.com/base32.html).
It is a format of its own and **not a mode of the Base32 of RFC 4648**. The
alphabet is `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, and the text is a number, with
its spare bits at the front where RFC 4648 has them at the end. Neither can read
the other's text.

```oberon
IMPORT E := Encoding, Crockford := Encoding.Crockford;

PROCEDURE Encode*(src: ARRAY OF BYTE; VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
PROCEDURE Decode*(src: ARRAY OF BYTE;
                  VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
PROCEDURE DecodePermissive*(src: ARRAY OF BYTE;
                            VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
```

The value has `ValueSize` bytes, 16, the most significant first. The text has
`TextSize`, 26. The length of `src` is the length of the input, so pass exactly
the bytes you mean. In Oberon 1.3 or later `WINDOW` selects them from a larger
array without copying:

```oberon
status := Crockford.Encode(id, WINDOW(line, start, Crockford.TextSize), n);
status := Crockford.Decode(WINDOW(line, start, Crockford.TextSize), id, n, at);
```

A window outside the array stops the program. When `start` comes from outside,
from a file or a message, check it first with `Bytes.ValidRange(LEN(line), start,
Crockford.TextSize)` of the standard library and refuse it yourself.

`dst` may be longer than the result, and its tail stays as it was. The two
arrays **may overlap in any way**. On failure `dst` and `written` stay as they
were, here too.

- `Encode` writes the canonical spelling: 26 characters, upper case.
- `Decode` reads that spelling and no other. Each value then has exactly one text,
  and comparing texts compares values. Use it for what a program wrote.
- `DecodePermissive` also reads lower case, `O` as 0, and `I` and `L` as 1, as
  Crockford allows for text that people copy. Several texts then mean one value,
  so compare the values, or encode again to get the canonical text.

The 26 characters could hold 130 bits. A first character above 7 would need the
two that are spare, and both decoders refuse it with NonCanonical instead of
dropping them. They do not skip hyphens, and there is no check symbol: one
character changed to another of the alphabet is the text of another value, and
no decoder can tell. What the 16 bytes mean, and whether a text is Crockford,
hexadecimal or a UUID, is for your program to decide.

## Statuses

Decoding checks the input before the room for the result, and sets `errorAt`
every time: a byte of `src`, or the place where one is missing. The module
`Encoding` has the statuses.

| Status | Meaning | errorAt |
|---|---|---|
| Ok | The result is in `dst` | -1 |
| InvalidRange | `used` is outside 0 through LEN(src) | -1 |
| NoSpace | Try again with a larger destination | -1 |
| InvalidDigit | A byte outside the alphabet | That byte |
| Incomplete | A digit or padding is missing | `used` |
| InvalidPadding | Misplaced padding, no second pad where one is due, or a byte after it | The first such byte |
| NonCanonical | Unused bits that are not zero | The last digit of Base64, the first of Crockford |
| InvalidLength | Crockford input is not 16 bytes or 26 characters long | Where the text stops, or 26, the first byte too many |

## What it costs

Time grows linearly with the input, and a Crockford call does the same small
amount of work every time it succeeds. All use constant local space and no heap.
The time taken depends on the bytes, so do not use these codecs where somebody
could learn a secret by timing them. Their speed has not been measured yet.

## Running the tests

The commands use a Unix shell. The tests, unlike the library, use `WINDOW` and so
need Oberon 1.3 or later.

```sh
git clone https://github.com/frogfishio/oberon-encoding
cd oberon-encoding
gritpack sync
oberon run --member tests
```

Success exits zero without output.

## Learn more

[oberonlang.org](https://oberonlang.org) describes the language;
[gritpack.org](https://gritpack.org/install/) describes installation.

## Licence

MIT, copyright Alexander R. Croft, published by Frogfish LLC. See [LICENSE](LICENSE).
