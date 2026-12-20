# Encoding · phase 1

`Encoding.Hex` and `Encoding.Base64` in `src/Encoding` implement strict whole-prefix transformations. `src/Encoding.ob` owns the statuses. They use constant auxiliary space and support identical source and destination arrays for prefix operations. The local package has no production dependencies. Keep Base32 and percent escaping here so URI and WebSocket can reuse it without importing network code.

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

- [ ] Add preflight sizing to each codec. `EncodedSize(count: INTEGER; VAR size: INTEGER): BOOLEAN` must reject negatives and unrepresentable output without computing an overflowing intermediate. For Base64 compute quotient and remainder before multiplying by four. Add checked nonzero-offset helpers for a selected input interval and output start. Require disjoint storage there and preserve the existing in-place prefix calls.
- [ ] Implement `Encoding.Base32` with the same Encode and Decode signatures, uppercase A–Z and 2–7, mandatory padding for incomplete groups and rejection of nonzero unused bits. Validate first, then expand backward or contract forward. Distinguish incomplete groups from malformed padding.
- [ ] Implement a byte-oriented component codec with explicit range arguments.

```oberon
PROCEDURE Escape*(src: ARRAY OF BYTE; start, count: INTEGER;
                  VAR dst: ARRAY OF BYTE; VAR written: INTEGER): INTEGER;
PROCEDURE Unescape*(src: ARRAY OF BYTE; start, count: INTEGER;
                    VAR dst: ARRAY OF BYTE; VAR written, errorAt: INTEGER): INTEGER;
```

`Encoding.Percent` passes through ASCII alphanumerics and `-._~` and emits uppercase hexadecimal for everything else. Decode exactly one layer and preserve literal plus. Form syntax and path separator policy stay in URI. Output capacity is caller-provided. Range errors precede syntax, which precedes capacity. Preserve destination and previous written on failure. Report absolute offending byte, exclusive end for an incomplete escape and −1 for non-source outcomes. Callers may retry NoSpace with a larger array. Do not implicitly interpret UTF-8.

## Gates

- [x] Complete the Bosun and legacy parity review across all four profiles, preserving the independent Hex and Base64 vectors and in-place lengths 0..256. Check `Zg==`, `Zh==` (NonCanonical), `Zg=` (Incomplete), malformed input with a short destination and tail sentinels.
- [ ] Base32 `f` → `MY======`, `foo` → `MZXW6===` and `foobar` → `MZXW6YTBOI======`. Reject `MZ======` and each illegal padding length. Percent-decode `%252F+%00` to bytes 25 32 46 2B 00 in hex. Test nonzero source offsets and every split inside a percent triplet before adding streaming state.
- [ ] Keep MIME line wrapping, permissive decoding and managed text helpers separate from these strict defaults.

## Residiuum · P4

- [x] Add Encoding.Base64Url with strict unpadded encode/decode. FB FF becomes -_8. Reject padding, the standard alphabet, length modulo four equal to one and nonzero unused bits.
- [ ] Keep Encoding.Base32 separate from Encoding.Crockford. The latter maps 16 bytes to exactly 26 characters, rejects a leading digit above 7 and round-trips zero, all FF and random identities. Check canonical form and accepted aliases against the C client. Test failed writes preserve every guard.

See the [dependency gates](../oberon-ecosystem/specifications/RESIDIUUM.md).
