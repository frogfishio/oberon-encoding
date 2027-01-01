# Limits

The codecs set no limit of their own on input or output. For hexadecimal and
Base64 you choose both arrays and the length, and for Crockford the format fixes
them. An invalid range or length, or too little room, is reported before any
destination byte or the count changes. The numbers below belong to the formats.

## base64-groups
- Value: 2, 3, 4
- Why: RFC 4648 sections 4 and 5 encode groups of three bytes as four Base64 characters. Partial groups contain one or two input bytes; standard Base64 pads the last group and Base64Url omits padding. Changing these values would produce text other implementations cannot decode correctly.
- At the limit: A complete group is encoded or decoded as one unit. A partial group uses the specified final characters; malformed padding or nonzero unused bits is rejected before the destination changes. Insufficient destination space returns NoSpace.

## hex-pairs
- Value: 2
- Why: Hexadecimal encodes each byte as two four-bit digits; accepting or emitting a different number would not represent the same byte sequence in the documented format.
- At the limit: An odd input digit count returns Incomplete. Encoding requires two output bytes per input byte and returns NoSpace without writing when the destination is short.

## crockford-128
- Value: 5, 7, 8, 16, 26
- Why: The format is one 128-bit value, 16 bytes of 8 bits, as Crockford Base32. At 5 bits a character it takes 26, which hold 130 bits, so the two spare bits at the front must be zero and the first character cannot exceed 7. Every program that exchanges these texts counts on that width. Another width would be another format.
- At the limit: An array of any other length returns InvalidLength, a first character above 7 returns NonCanonical at byte 0, and a destination under 26 or 16 bytes returns NoSpace. Nothing is written in any of these cases.
