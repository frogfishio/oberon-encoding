# Changelog

## 0.1.0

- Provide strict unpadded Base64Url alongside hexadecimal and padded Base64.
- Provide `Encoding.Crockford`: 128-bit values as exactly 26 characters of
  Crockford Base32, with a canonical decoder and a separate permissive one.
- Add the status `InvalidLength` for input whose length the format fixes.
- License the package under MIT.
