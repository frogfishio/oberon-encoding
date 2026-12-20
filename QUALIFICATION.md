# Encoding 0.1.0 qualification

For the current capsule, lock and installation results, see [installation documentation review](#installation-documentation-review).

The candidate adds strict unpadded Base64Url while preserving Hex and padded
Base64. It is dependency-free and MIT licensed. Publication requires separate
authorization. The [original tests](evidence/archive/tests) and [baseline
inventory](evidence/archive/inputs.sha256) are retained; the former active
`tests/check.py` was removed only after comparison with its archive and parity
review. The [current input inventory](evidence/assignment-002/inputs.sha256)
covers source, tests, examples, Bosun, manifest, README and license; evidence
and this record are excluded.

Terra runner authored implementation and tooling; Terra dist authored the
public client, distribution and documentation. Astra independently reviewed
and ran these checks on Victus Linux x86-64. The pinned Oberon compiler is
1.0.0+build-371, SHA-256
`1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`.
[Tools](evidence/assignment-002/tools.log) and gate logs are local unsigned
evidence; the four profiles are flags on one compiler, not four compilers.

## Behavior and controls

The client retains prior malformed, exact-fit, short-output, tail and retry
cases. It uses 12 independent literal vectors for each codec, plus 257 in-place
prefix lengths per codec. URL checks include FB FF → `-_8`, padding, both
standard-only characters, incomplete length, both trailing-bit widths, range,
syntax before capacity, unchanged output and written, and error offsets. The
public consumer tests a short decode and retry. Counts describe fixed calls
and loops, not runtime assertion telemetry.

Astra ran baseline legacy heap-free and debug-heap-free checks, discovery,
pack and the shared runner. For each profile, both Bosun and the preserved
comparison-only [legacy driver](evidence/assignment-002/legacy-encoding.py)
ran the same expanded client and oracle, with fresh isolated mutations. The
[machine-readable matrix](evidence/assignment-002/matrix.json) records all
20 pairs, client exits and executable digests; every paired executable digest
matched. Debug is plain; optimized is `-O`; heap-free is `-O --heap none`;
debug-heap-free is `--heap none`.

| Case and observable change | Debug | Optimized | Heap-free | Debug heap-free |
|---|---:|---:|---:|---:|
| Clean | 0 | 0 | 0 | 0 |
| bits: disable low-bit validation for two-digit remainder | 41 | 41 | 41 | 41 |
| short: set written on refused encode | 42 | 42 | 42 | 42 |
| wrong: change expected error offset, runner control only | 41 | 41 | 41 | 41 |
| Restored | 0 | 0 | 0 | 0 |

The patches, logs and gate JSON for each case and profile are retained in
[evidence](evidence/assignment-002/). Neither an unrelated build failure nor
an oracle change counts as mutation detection. The client runs through Bosun
with `bosun test compiler=ABS scratch=ABS profile=PROFILE`; mutate with
`bosun mutate compiler=ABS scratch=ABS profile=PROFILE fault=bits` or
`fault=short`. Use a fresh scratch and a separate Victus gate unit for each.
The old runner's original fixture remains in the archive; the comparison
adjustment takes one profile per gate unit and uses the same expanded fixture.

## Historical local distribution

The historical pre-documentation-review `bosun check` produced capsule SHA-256
`1966d69b335b473726b2ec4ba787486078ec0fc5693838df9a7dd10c02233bd7`.
Astra ran a clean install and cold frozen restore through a local read-only
fixture, with one capsule GET each. All seven installed files matched the
checkout, the lock was unchanged and both installed examples passed. Both
executables had SHA-256
`f84ab7278a6f74f765dd89eca3a0884c6c367bc5a080189dafee6d2c203524cc`;
the [historical consumer lock](evidence/assignment-002/pre-readme-review/consumer.lock) had SHA-256
`e4e42177a081dfa94765f84e2ce85d282a46e8e62ea6a970946957a9e2c72ca2`.
See the retained install and restore logs and gate records. The loopback
fixture is local evidence and does not establish public registry availability.
The checkout README documents the exact Bosun install and restore arguments;
each runs separately using the same fresh scratch and staged hub.

An earlier README prose correction changed the then-current packed capsule. Astra repeated
discovery, pack, shared test, install and restore; see `encoding2.*` evidence.
Algorithm and parity results are reused because source, test, compiler and
profiles did not change. The earlier capsule and lock evidence are retained.

## Installation documentation review

The consumer command now quotes the exact version constraint for Bash and zsh
and separates public-registry and local-hub instructions. Astra verified both
shells receive the same literal argument; the original zsh failure is retained.
Only README prose changed, so earlier implementation and mutation evidence
remains applicable. The former [qualification and inputs](evidence/assignment-002/pre-readme-review/)
remain archived.

Astra repacked and installed the local capsule SHA-256 `ee538f9299bd3db8ce1edf15f084c21cf97018eb15f0d495b27d24c5d313de2b`, then
restored the same [consumer lock](evidence/assignment-002/consumer.lock) with
SHA-256 `42ae61c255e254a3a61d919f88149d296ddf49178f5fa01e4e59aa0259952c82` in a fresh cache. Install passed 19 steps, restore 16,
with one capsule GET per run; installed files and executable matched. Both
current example executables have SHA-256 `f84ab7278a6f74f765dd89eca3a0884c6c367bc5a080189dafee6d2c203524cc`. Review
logs, gate JSON and the refreshed [input inventory](evidence/assignment-002/inputs.sha256)
are retained. Local fixture results do not establish public availability.

## Pattern disposition

Extends [pattern 3, preflight and commit](../oberon-ecosystem/patterns/bytes.md#expand-and-contract-in-place): the [RoundTrip client](tests/src/Main.ob) checks all 257 prefix lengths, and bits and short controls test validation and refusal. Backward expansion and forward contraction apply only to identical starts or disjoint storage.

Terra authored this disposition. Astra reviewed the caller and independently replayed the heap-free client; see the retained `review.encoding.replay` log and gate record.
