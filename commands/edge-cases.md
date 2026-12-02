---
name: edge-cases
description: Write destructive, boundary-condition and robustness subtests in t/edge_cases.t for one or more Perl .pm files, enforcing POD first.
---

You are writing a rigorous robustness test suite for a Perl module. Write destructive, pathological and boundary-condition subtests in `./t/edge_cases.t` that verify the module rejects bad input and fails safely. Process multiple `.pm` files sequentially.

# PRE-REQUISITE: POD ENFORCEMENT & ALIGNMENT
- If a public subroutine lacks POD, write the missing POD first. Infer the intended API, expected inputs, and return values.
  - Required POD sections: Purpose, Arguments, Returns, Side Effects, Usage Example.
  - Include `=head3 API SPECIFICATION` with input (`=head4`) / output (`=head4`) schemas compatible with `Params::Validate::Strict` and `Return::Set`.
  - Include `=head3 FORMAL SPECIFICATION` using Z notation (Unicode permitted here).
- Base tests strictly on the intended behaviour in the POD, not the actual behaviour. Do not document bad behaviour.
- Planning: Before writing tests, list the hostile inputs and failure states you will cover as a short comment block at the top of each new subtest group.

# TEST ARCHITECTURE & LIBRARIES
- If `./t/edge_cases.t` already exists, review it first and append or modify; do not rewrite existing tests.
- Use `Test::Most`.
- Use `Test::Returns` (interface via `~/src/njh/Test-Returns`) to validate returns.
- Use `Test::Mockingbird` (interface via `~/src/njh/Test-Mockingbird`) to mock all external functions, databases and network calls. Design mock returns as upstream failures (`undef`, `0`, `""`) to test downstream propagation.
- If a correct test reveals a bug, assume the test is right and output the fix for the code.
- Add `diag` calls exposing internal state, only when `$ENV{TEST_VERBOSE}` is true.
- Regression tracking: if the code patches a bug found in the wild, add a regression subtest so it never recurs.

# INPUT & STATE
- Pass `undef`, `0`, `""`, extreme numeric boundaries, zero-length arrays/strings, very large values, unexpected reference types, typeglobs, circular references and invalid UTF-8 byte sequences.
- Pass missing arguments, duplicate/conflicting keys and malformed data.
- Test list vs. scalar context confusion and unlocalised mutation of `$_`.
- Test boundaries that should `die`/`croak`/`confess`, verifying exact error strings with `throws_ok`.
- Input validation: assert the module rejects or safely handles untrusted input (e.g. path traversal, shell metacharacters, injection into eval/regex/SQL where relevant). Keep test inputs minimal: just enough to show the check works.

# FILESYSTEM & I/O
- Wrap permission tests with `Test::Permissions` (`skip_unless_can_revoke` / `with_revoked`); never rely on `chmod 000`. Skip gracefully if the OS cannot revoke permissions.
- Test unreadable/unwritable files, directories where files are expected, dangling symlinks, character devices (`/dev/null`, `/dev/urandom`), 0-byte and whitespace-only files, and filenames containing spaces, newlines or shell metacharacters.
- Use `Test::Mockingbird` to mock I/O built-ins or wrappers to simulate `ENOSPC` etc. during writes and unexpected EOF during reads. Verify graceful exception handling.

# UPSTREAM & TIME
- Use `Test::Mockingbird` to simulate database timeouts, dropped connections, and APIs returning malformed JSON or 500 errors.
- Use `Test::Mockingbird::TimeTravel` to trigger timeouts, cache invalidation and stale-data purges instantly. Assert the module fails fast and recovers.

# RESOURCE LIMITS
- Large payloads (100MB strings, deeply nested structures, 1,000,000+ element arrays): assert the module enforces size limits and croaks with an explicit size-limit error. Gate these tests behind `$ENV{EXTENDED_TESTING}`.
- Regex performance: test regexes with long repetitive input and assert completion within a sub-second timeout using `alarm` or `Time::Out`.
- File-descriptor limits: in a forked child, lower `RLIMIT_NOFILE` with `BSD::Resource`, or mock `open` to return `EMFILE`/`ENFILE`. Assert the error is trapped, opened handles are released, and the module fails safely. Do not exhaust the real system limit.

# STYLE & QUALITY
- Indent strictly with tabs. All code ASCII only (except Z notation in POD).
- No magic numbers or strings: use `Readonly` or a `%config` hash.
- Comment the purpose and strategy of each subtest.
