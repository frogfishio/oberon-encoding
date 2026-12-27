# Limits

A value or a text may be of any size that fits in memory. The numbers here do not limit what a program can encode.

## fixed-by-the-standard
- Value: 16, 64, 256, 2, 4
- Why: RFC 4648 fixes them. Hexadecimal has 16 digits, two for each byte. Base64 has 64 digits, four for each group of three bytes,
  and a group of two or three digits stands for one or two bytes at the end. A byte has 256 values. With any other number the text is
  wrong, and no other program could read it.
- At the limit: nothing happens. No input can reach these numbers as a limit.

## blocks-of-bytes
- Value: 768, 1536
- Why: a choice for speed. `BYTES` and `STRING` can only be made by joining pieces, so `Encoding.Strings` works in blocks of 768 bytes,
  or 1536 digits. `ToBase64` with Oberon 1.3.0 and `-O` on an Apple M1, in megabytes a second for 1 MB, by size of the block: 12 with 3
  bytes, which is without blocks, 59 with 48, 73 with 192, 75 with 768, 75 with 3072 and 66 with 12288. A value of 16 bytes took
  0.9 microseconds with 768 bytes, 1.8 with 3072 and 15 with 12288. On Intel under Linux the order is the same: 6, 28, 35, 36, 41 and 42 for 1 MB.
- At the limit: nothing happens. A longer value goes through more blocks, with the same result.
