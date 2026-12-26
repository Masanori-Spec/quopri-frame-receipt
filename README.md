# QuopriFrameReceipt

[配布ZIPをダウンロード](./QuopriFrameReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline workbench for preserving selected byte observations while changing Python quoted-printable decoding policy. A body decoder and a Q-style header payload decoder disagree on raw underscores. Soft line breaks, invalid bytes following equals signs, repeated decoding, and EOF also change results. Review precise per-pass byte provenance and a minimum permitted correction before moving a decoding pipeline.

The input is **synthetic byte hex** only. No mail client, address, message retrieval, multipart/MIME parsing, RFC encoded-word parsing, charset conversion, network, filesystem traversal or sending. The term header refers solely to the public API's header boolean; this is not an email validator or a security/sanitization tool. Output is opaque raw bytes, potentially including NUL or invalid UTF-8. The permissive CPython results below are observations, not claims that malformed input is standards-compliant.

## Run

CPython 3.12 standard library, verified 3.12.16. Runtime semantic checks required, no installation or network.

    python3 -B quopri_frame.py plan examples/01-header-underscore.json --out receipt.json --export replay
    python3 -B quopri_frame.py check examples/01-header-underscore.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir rerun

Paths must be fresh, never overwrite. Success produces a receipt and optional standalone replay source, recipe, full trace, observations, exact final bytes (.decoded) without adding LF, and .frames.json with per-pass token evidence. Plan/replay exit 0 certified, 3 HOLD, 2 invalid input or I/O failure. Check recomputes the entire receipt including a correct HOLD, and exits 2 on alterations. App diagnostic exit_code is a representation, not a subprocess exit status.

## Observed behavior

- Raw A_B gives A_B in body mode and A space B in header mode. =5F gives an underscore in both, even in header mode: a new header pass may turn that emitted underscore into space.
- =3D41 gives =41 in one pass and byte 41 (hex) in two. Explicit passes are visible; decoding is not generally idempotent.
- =xx where both x are ASCII hexadecimal digits emits one byte. Hex case is immaterial to value, but provenance preserves original spelling. == emits one equals sign. A final unpaired equals sign disappears. Invalid =G0 and =0 are preserved as literal equals plus subsequent bytes, and any subsequent raw underscore is still affected by header mode.
- = followed immediately by LF or CRLF is removed. Tested CPython also discards from =CR up to and including the next LF, or until EOF when none exists; malformed CR-tail is a distinct category, not a valid soft CRLF. A space or tab between equals and LF is not that soft break. Ordinary raw LF, CRLF, spaces, tabs, NUL and high bytes survive.
- Each token's source and output ranges are half-open byte offsets in its own pass. Empty output is a zero-width span; offsets never refer directly to original input after later passes.

## Contract v1

- 1..48 independent sites, each old policy plus 1..5 distinct allowed choices. Choice 0 is initial candidate. Stage 0 represents empty byte output. Each site re-reads its chosen original fixture stream; within a policy, 1..3 operations execute sequentially.
- Policy keys: stream (A/B/C/S/O), operations (body/header strings). Both operations decode using the public quopri.decodestring(bytes, header=...) API; also compare binascii.a2b_qp with the same flag. No encoder, arbitrary code, arbitrary callable or text decoding.
- 1..6 named fixtures; each streams object has exactly the five slots (lowercase even-length hex, up to 512 bytes per slot, total <=2048 bytes per fixture). Empty allowed. Probes: distinct lower hex 1..8 bytes, <=16.
- Views: 1..60, keys id/fixture/stage/metric/target, at least one hard target. target old/candidate means exact equality to that reference; soft only contributes to secondary objective. count additionally takes a declared probe and counts non-overlapping bytes.
- Metrics: state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count; parts/passes/hex_count/soft_lf_count/soft_crlf_count/cr_discard_count/trailing_equals_count/malformed_equals_count/double_equals_count/underscore_count/value_evidence/diagnostic/unsafe_hex. All operation counts aggregate across passes. UTF-8 flag reports whether strict decoding would succeed, not whether output is intended text.
- Per-pass evidence: operation, input/output hex, ordered tokens (literal, hex_escape, soft_lf, soft_crlf, discard_cr_tail, trailing_equals, malformed_equals, doubled_equals, header_underscore), raw/emitted hex, source_span and output_span. Full native output from both APIs and native prefix outputs at complete-token cuts compared with modeled bytes. An isolated prefix ending at a malformed equals token may turn into a trailing equals, so that prefix cut is deliberately excluded; oracle still compares that token's exact source/output spans. Prefix evidence checks context-preserving cuts, not isolated token decodes or native instrumentation.
- Runtime gate CPython 3.12 and semantic probes. Unsupported version or any modeled/native mismatch is HOLD. Identical successful policies may be cached inside one fixture trace; other traces evaluated separately.
- Objective: fewest edited sites versus choice 0, then fewest changed views (including soft), then lexicographically smallest choice-index vector. Complete first feasible edit-depth before selecting. Evaluation cap 1..10,000 (default 10,000); incomplete proof HOLD. Contract/receipt JSON cap 6 MB. Scope limited to declared choices, fixtures, and observations, not all future inputs.

## Verification and primary references

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

[Python 3.12 quopri](https://docs.python.org/3.12/library/quopri.html), [Python 3.12 binascii](https://docs.python.org/3.12/library/binascii.html), [CPython quopri](https://github.com/python/cpython/blob/v3.12.16/Lib/quopri.py). Existing APIs decode/encode quoted-printable directly; RFC descriptions define transport syntax. The addition here is byte-level provenance, differential validation across body/header and repeated passes, explicit distinction of malformed behavior, and bounded minimum policy-edit proof. Independent regex oracle verifies complete state and Cartesian choices; all 65,536 two-byte suffixes after equals and all 256 one-byte suffixes were tested under both modes, with direct CPython comparisons. Other versions and full MIME parsers are outside scope.

All data synthetic. See VALIDATION.md and verification JSON. MIT; all inherited MIT contributor notices retained. Python itself is external and not distributed.
