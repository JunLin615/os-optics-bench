# Contributing

Use [GitHub Issues](https://github.com/JunLin615/os-optics-bench/issues) for case proposals, physics corrections, ambiguities, scoring problems, and tooling changes. Open a focused pull request against `main` for implementation; do not push changes directly to `main`.

For a benchmark case, describe the free-space experimental objective, assumptions, given quantities and units, requested observables, plausible valid alternatives, known failure modes, and an autonomous way to verify each scored claim. Cite sources or label synthetic scenarios accurately. Keep benchmark science independent of any agent framework, tool, vendor, or component SKU. Purely on-chip and fiber-only problems are outside the core scope. New cases start as drafts and need executable or calibrated autonomous scoring before entering a scored release. Do not copy third-party question text without permission.

Canonical case YAML is the source of truth. Rendered HTML and Markdown are generated artifacts. The original 64-case HTML seed is preserved as provenance and must not be edited. Pilot content is authored in English first; a Chinese version can follow once the English cases are finalized.

For case changes, useful checks include `python tools/validate_cases.py`, `python -m unittest discover -s tests`, and `python tools/render_cases.py --check`. Include the case IDs or files changed, scientific justification, validator evidence, accepted alternative answers tested, and any unresolved limitations. A case with uncertain physics or unreliable automatic scoring should remain in development or be quarantined, rather than enter a scored release.

Owner-authorized Developers can [decide architecture and technical versions](AGENTS.md#developer-authority)
and [manage issues within their assignment](AGENTS.md#github-issues) without further approval.
Release numbering and publication require separate authorization.

## CI policy and budget

### Targets

| Change | Feedback target | Runner minutes per revision |
| --- | --- | --- |
| Ordinary pull request | median 5 min, P90 10 min | at most 10 (provisional) |
| Documentation only | 2 min | as low as the release pins below allow |

These are optimization targets. They are never a timeout, a new required check, or a reason to lower coverage, tolerances or scoring evidence.

### What runs when

| Event | Workflows |
| --- | --- |
| Pull request, any change | `ci.yml` (job `validate`), `evaluation.yml` and `campaign.yml`, each in full |
| Push to `main` | the same three |
| Push to `feat/**`, `fix/**` or `research/**` | `ci.yml` and `evaluation.yml`, in addition to the pull request runs |
| Push to `baseline/**` | `campaign.yml`, in addition to the pull request run |

There is no path selection and no scheduled, manual or release-only workflow. A measured revision cost 7.6 runner minutes and 3.7 minutes of feedback (runs 43061052102, 43061052252 and 43061052079), whatever it changed, so documentation-only changes currently miss their target.

Push duplicates are the largest measured waste. In the Actions history from 2026-09-28 to 2026-12-23, 24 of 26 pull request revisions outside `main` were on a prefix in the table and ran twice; the push runs added a median of 3.7 runner minutes per revision, 88 in total. The two measured `feat/**` revisions with today's three workflows cost 15.6 and 16.8 runner minutes, against about 7 for the same workflows on a prefix outside the table, so such branches miss the runner-minute target.

- The existing workflows remain active as release evidence. `validate` and the other results
  are advisory for development. Evaluation and campaign checks cover additional claims.
  A Publisher can use those results for the candidate to which they apply.

- Use a branch prefix that is not in the table, such as `docs/` or `agent/`. The same revision is then checked once instead of twice.

### Workflow files are release evidence

`ci.yml` is pinned by SHA-256 in `benchmark/releases/0.1.0-rc1.json`, and `ci.yml` and `evaluation.yml` in `benchmark/releases/0.2.0-rc1.json`. Changing one byte of them, comments included, makes `qualify_release.py --check` or `qualify_vnext.py --check` fail. Before editing, renaming or removing any workflow, find its pins on `main` and on any open release branch:

```sh
git grep -n '\.github/workflows/' -- benchmark/releases tools
```

Do not regenerate a release candidate manifest, or drop a file from its evidence list, to get a CI edit through. How frozen releases are verified after a workflow changes is a maintainer decision that needs its own pull request. Once it is settled, remove the known repetition first: the unit suite runs in two workflows, `qualify_release.py --check` in three and `qualify_vnext.py --check` in two.

### Adding or changing a check

- State in the pull request what the check catches, its trigger, frequency and runner minutes, and what it replaces. Remove duplicated work before adding jobs or shards.
- If a check stops running on every pull request, name the trigger that still runs it.
- Selection by path must run everything for an unknown path, an unknown event or a missing comparison base, and must see deletions and both sides of a rename. Checks hash or read case files, fixtures, `runs/`, schemas, `tools/`, `tests/`, generated question views and the generated reports in `docs/` (coverage, scoring readiness, qualification and campaign results), so a Markdown suffix alone does not make a file prose.
- A selected job that is skipped, cancelled or failed never counts as a pass, and the workflow's result must show it.
- Changes to scoring, physics, schemas, dependencies, release evidence or CI may exceed the targets. Record the reason and the actual cost in the pull request.

### Measuring and reviewing the cost

- Feedback time runs from the creation of the first applicable workflow to the end of the last applicable one, queues included. Report the median and nearest-rank P90 of first-attempt successes, with the sample size.
- Runner minutes are the sum of job durations over all validation workflows of one revision, push duplicates included. Report documentation, ordinary, broad-risk and release changes separately, and the total per merged pull request separately again.
- Use existing Actions records. Do not add CI to measure CI.
- Review the cost at each release, or when the ordinary P90 misses its target two weeks in a row. Look at the slowest steps, repeated work and regressions that escaped, then tune the checks or restore protection, and record any exception.

### Local runs

Developers choose checks and reviews, including none. Advisory results do not block development merges. Report known failures honestly and keep release qualification separate.

## Licensing

The code is MIT licensed under [LICENSE](LICENSE). Benchmark questions, gold specifications, the preserved seed, generated question-bank views, and narrative documentation are CC BY 4.0 under [LICENSE-CONTENT](LICENSE-CONTENT). Contributions to each category are made under its stated license. Declare any third-party material separately; its original license continues to apply.
