# Instructions for coding agents

- Build an autonomous-agent benchmark for **free-space optical experimental reasoning**. Physics correctness and testable experimental requirements outrank implementation convenience.
- Keep scientific cases and gold specifications independent of OpenSci, optical-design packages, agent frameworks, vendor identifiers, and supplier SKUs. Tool adapters belong outside the canonical benchmark.
- Specify normal tool and case-library access in evaluation protocols, never in scientific case prompts. Use case-level apparatus constraints only when the experiment itself imposes them; matched protocols must present identical scientific question bytes.
- Exclude purely on-chip and purely fiber-only systems from the core. A fiber interface can appear in an otherwise free-space experiment.
- Author new pilot and design content in **English first**, per the current project instruction. The original 64-case Chinese HTML is preserved, unchanged, as source provenance. Add a corresponding Chinese presentation once the English content is close to stable, sharing case identity and lineage.
- Canonical machine-readable case files are the source of truth. Generate clean question-bank HTML and Markdown; never hand-edit generated artifacts or turn them into tutorials or conversations. Keep gold material out of the default public question view.
- Normal benchmark execution and grading must never require an expert in the loop. Use unit-aware numerical checks, executable physics, structured constraints, and calibrated bounded semantic judging as appropriate. Do not mark a case release-verified until its autonomous oracle is tested against valid alternatives and adversarial invalid answers.
- Run `python tools/validate_cases.py`, `python tools/check_corpus.py`, `python -m unittest discover -s tests`, `python tools/run_case_fixtures.py`, `python tools/check_verification_status.py`, `python tools/render_cases.py --check`, `python tools/generate_coverage.py --check`, and `python tools/qualify_release.py --check` before a PR. Keep the original HTML seed unchanged.
- Use GitHub Issues for design problems and focused PRs against `main` for changes. Explain scientific assumptions, case lineage, accepted alternatives, validator evidence, and limitations. Do not expand the case bank merely to increase its size.

## GitHub issues

Owner-authorized Developers may create, update, comment on, close and reopen GitHub issues
within their assignment without further approval. Never delete issues.

- For a full fix, prefer `Closes #123` in the PR description so the issue closes on merge
  into `main`. Developers may also close resolved issues directly, including earlier fixes.
- For partial work, use `Refs #123`, record what remains and keep the issue open.
  Reopen an issue if the problem persists or returns.
- Close duplicates with a link to the issue that tracks the work. Briefly explain why
  an obsolete issue no longer applies.
