# Contributing
1. Keep game-rule logic in `core/` with tests in `tests/core_tests.cpp`; keep SQL in `Repository`.
2. Run `ctest --test-dir build` before opening a PR.
3. **Policy:** PRs adding process injection, memory access, file tampering, anti-cheat evasion or Premier/Competitive compatibility claims will be closed.
4. Don't commit Valve artwork; use the importer to fetch images locally.
5. Style: C++17, no exceptions across module boundaries, prefer small classes; document public headers.
