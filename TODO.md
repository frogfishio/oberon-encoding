# Encoding

`Encoding.Hex`, `Encoding.Base64` and `Encoding.Base64Url` are strict transformations of the first `used` bytes of an array, in place if wanted. `Encoding.Crockford` transforms one 128-bit value and takes whole arrays, from which callers select with WINDOW. `src/Encoding.ob` owns the statuses. The package has no production dependencies. Keep Base32 and percent escaping here so URI and WebSocket can reuse them without importing network code. Built and tested with the pinned 1.3.0 development compiler.

```oberon
IMPORT E := Encoding, B := Encoding.Base64;
VAR status, used, at: INTEGER; data: ARRAY 128 OF BYTE;
BEGIN
  data[0] := 102; used := 1;
  status := B.Encode(data, used, data, used);
  IF status = E.Ok THEN status := B.Decode(data, used, data, used, at) END;
  ASSERT((status = E.Ok) & (used = 1) & (data[0] = 102))
```

## Next public surfaces

- [x] Settle how a codec takes part of an array. Hex, Base64 and Base64Url keep `used` and InvalidRange, as their callers have them. A new codec takes the whole array, uses `LEN(src)`, and lets callers pass `WINDOW(a, start, count)`. Crockford is the first.
- [ ] Add preflight sizing to the codecs of variable length. `EncodedSize(count: INTEGER; VAR size: INTEGER): BOOLEAN` must reject negatives and unrepresentable output without computing an overflowing intermediate. For Base64 compute quotient and remainder before multiplying by four.
- [ ] Implement `Encoding.Base32` with whole-array Encode and Decode signatures, uppercase A–Z and 2–7, mandatory padding for incomplete groups and rejection of nonzero unused bits. Validate first, then expand backward or contract forward. Distinguish incomplete groups from malformed padding.
- [ ] Implement a byte-oriented component codec over whole arrays.

```oberon
PROCEDURE Escape*(src: ARRAY OF BYTE;
                  VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
PROCEDURE Unescape*(src: ARRAY OF BYTE;
                    VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
```

`Encoding.Percent` passes through ASCII alphanumerics and `-._~` and emits uppercase hexadecimal for everything else. Decode exactly one layer and preserve literal plus. Form syntax and path separator policy stay in URI. Output capacity is caller-provided. Syntax errors precede capacity. Preserve destination and previous written on failure. Report the offending byte of src, LEN(src) for an incomplete escape and −1 for non-source outcomes. Callers may retry NoSpace with a larger array. Do not implicitly interpret UTF-8.

## Gates

- [x] Complete the Bosun and legacy parity review across all four profiles, preserving the independent Hex and Base64 vectors and in-place lengths 0..256. Check `Zg==`, `Zh==` (NonCanonical), `Zg=` (Incomplete), malformed input with a short destination and tail sentinels.
- [ ] Base32 `f` → `MY======`, `foo` → `MZXW6===` and `foobar` → `MZXW6YTBOI======`. Reject `MZ======` and each illegal padding length. Percent-decode `%252F+%00` to bytes 25 32 46 2B 00 in hex. Test nonzero source offsets and every split inside a percent triplet before adding streaming state.
- [ ] Keep MIME line wrapping, permissive decoding and managed text helpers separate from these strict defaults.

## Residiuum · P4

- [x] Add Encoding.Base64Url with strict unpadded encode/decode. FB FF becomes -_8. Reject padding, the standard alphabet, length modulo four equal to one and nonzero unused bits.
- [x] Add Encoding.Crockford, separate from Base32: 16 bytes to exactly 26 characters, a first character above 7 refused, zero, all FF, single bits and patternless values checked against `tests/model/crockford.capt`, every byte in every position, every overlap. Decode is canonical. DecodePermissive also takes lower case, O, I and L, as the C client does. Neither skips hyphens and there is no check symbol, as in that client.

See the [dependency gates](../oberon-ecosystem/specifications/RESIDIUUM.md).

## Oberon Patterns review

The codecs apply the byte handbook preflight-and-commit and expand/contract-in-place patterns: validate before writing, expand backwards and contract forwards. Crockford reads its whole small input first, so any overlap is safe. The public tests check failure atomicity and aliasing; revisit if a streaming API is added.
