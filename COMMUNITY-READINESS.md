# AI Lounge contribution readiness

Baseline: 2026-12-19. Documentary review only; no installation or tests executed.

| Criterion | Baseline evidence / remaining work |
|---|---|
| Problem statement | README describes agent skill lifecycle and external skill quarantine |
| Verified installation | README and docs/quickstart.md exist; verify from fresh clone using documented make install / uv workflow |
| Five-minute example | README scaffold/compile/mock run; measure and verify |
| License | Apache-2.0 LICENSE |
| Architecture | .governance/diagrams.md exists; verify lifecycle architecture coverage and accuracy |
| CONTRIBUTING.md | Existing guide; keep governance task-card workflow |
| Tests and CI | bbsctl/tests/test_eval.py, test_lock_digest.py, api/tests/test_api.py exist; verify actual CI workflow and run |
| Good first issues | Existing issue #17 |
| Help wanted | Publish bounded evaluation/reproduction request |
| Evaluation | Existing test_eval.py and docs/recipes/how-to-run-pipeline.md; document reproducible fixtures, outputs and limits |
| Releases | docs/recipes/how-to-release-pypi.md exists; verify tags, release artifacts and notes |
| Security | SECURITY.md proposed; confirm private reporting channel |

## Reproducibility challenge

Use the README's scaffold, compile and mock-run sequence in an isolated checkout with synthetic skill content. Record revision, environment, command output, generated compile report and elapsed time. Add one invalid metadata fixture to test rejection without running untrusted scripts. Document which stages are mock-only and which require external tools, network or credentials.

## Contributions

- Start with #17 and follow CONTRIBUTING.md, including the required issue task card.
- Help wanted: design deterministic positive/negative skill validation fixtures and document evidence manifest reproducibility. Use existing test patterns; no external credentials or real skill execution required.
