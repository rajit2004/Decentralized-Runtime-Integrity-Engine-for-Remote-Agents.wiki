# Testing & CI

## SelfTest - 56 checks, pure JDK, exit 1 on failure

```powershell
javac -d out (Get-ChildItem -Recurse java/src/*.java)
java -cp out integrity.test.SelfTest
```

Coverage:

* Keccak-256 vectors + all 4 function selectors (verified against `ethers`)
* Ed25519 roundtrip, tampered field, wrong `seq`, corrupted signature
* Raw-bytes `hComb` rule (and that hex-concat is a *different* wrong value)
* Full attack table: `OK`, `POLICY_BIN/CFG/MEM_CHANGED`, `MEASURE_MISMATCH_BIN/CFG/MEM`, `SIG_FAIL`, `COMB_MISMATCH`, `PREV_HASH_BREAK`, `STALE_REPLAY` (old ts + seq reuse)
* Sustained-tamper regression (POLICY stays POLICY across cycles, recovery -> OK)
* Key pinning: key swap -> `KEY_MISMATCH`, pin present + matching key -> OK, legacy unpinned baseline still boots
* Witness: 3-line chain verifies, edited line breaks the chain, wrong boss key rejected
* Dashboard: /api/status witness object serialized (chainOk / lines / lastSeq), null when unset
* Merkle 10k-leaf build under budget + proof verify/reject
* ABI layout: selectors, string offsets, seq word, sig offset
* `SeqStore` roundtrip and genesis default

## CI - every push and PR

Workflow: `.github/workflows/ci.yml`

| Gate | Catches |
|---|---|
| `javac` full build | compile breakage |
| `javac --release 17` | accidental Java 18+ APIs |
| `SelfTest` (56 checks) | verifier/crypto/chain regressions |
| `node --check web/app.js` | dashboard JS syntax |
| `git ls-files --eol` on the 2 hashed files | LF/CRLF baseline portability break |
| Live smoke: boot -> must reach GREEN | fresh-clone boot regression |
| Live smoke: tamper -> RED `POLICY_CFG_CHANGED` -> restore -> GREEN | verdict regression |
| `npx hardhat compile` | Solidity breakage |

The live smoke test runs against a **fresh checkout with auto-generated keys**, which is why the committed baseline ships unpinned: every clone must boot GREEN on its own.

## Benchmarks

Measured numbers (not promises) live in the repository under `docs/BENCHMARKS.md`:

* Pipeline avg 4ms (measure 0.6, sign 1.6, verify 2.0), worst 24ms over 20 trials.
* Detection = next 5s interval + pipeline.
* Merkle: 10k-leaf root ~93ms; 1 root/min = 0.0167 TPS vs naive 2000 TPS (120,000x headroom).
