# Modular AI coding contract

Read README.md, docs/08-core-freeze-plan.md, docs/09-architecture-audit.md, docs/06-roadmap.md and docs/05-tests.md for substantial changes. Keep the learning atlas and prototype compatibility validator distinct from an actual model runtime. Registry/schema and manifest contracts own module compatibility; do not add a second validator or pretend diagram rendering proves execution.

Run `python3 tests/validate_bundle.py`, `python3 -m unittest discover -s tests -p 'test_site.py'`, and `python3 tools/build_site.py` for applicable work. Inspect the generated site; keep generated artifacts derived from their authored inputs.

## Shared agent-assisted development

Follow the [Superior MI agent-assisted engineering standard](https://github.com/Superior-MI-Labs/.github/blob/main/docs/architecture/AGENT-CODING.md) for coding tasks, within this repository's existing owner, scope and release gates.

- Start from live branch/revision, applicable instructions and relevant source/tests; check ongoing PRs. Clarify the outcome and acceptance evidence; isolate independent changes and keep one owner per responsibility.
- Reproduce or characterize behavior first when feasible; make a focused patch, then run the existing applicable checks. For UI changes, inspect actual local/fixture behavior. Never weaken tests or invent verification.
- Review the exact diff; report revision, checks and actual outcomes, limitations and remaining gates. No new privileges, paid usage, external effects or release authority are granted by these instructions.
