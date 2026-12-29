# Project Progress - SAM_BHoM (2026-Q4)

## Q4 release merged into master (SAM_BHoM#14) - 2026-12-29

- **PR/status:** [SAM_BHoM#14](https://github.com/SAM-BIM/SAM_BHoM/pull/14) merged into `master` at `e9e88e5a88d9500ad671f7fa17dea6aadf6d4bf6` on 2026-12-29.
- **Work:** promoted `release/2026-Q4` (`746d9b40e8df79a7a822a12f95462b0628eba224`) into `master` with a merge commit. The merge tree equals the release tree.
- **Decisions:** the release branch is `sow/2026-Q4` without the internal agent and continuity files; other internal-looking documentation is retained, and non-essential documentation housekeeping is deferred to Q1 (owner, 2026-12-29).
- **Validation:** push-to-`master` runs on the merge commit: [Build (Windows) success](https://github.com/SAM-BIM/SAM_BHoM/actions/runs/52542266835).
- **Remaining gaps:** Not done, as instructed: installer, tags, publication, deployment, quarter freeze, Q1 bootstrap. `sow/2026-Q4` and `release/2026-Q4` are kept.
- **Follow-up:** none for this merge. Installer, tags and publication remain a separate owner decision.

## Q4 agent instructions rollout closeout - 2026-10-12

- SAM-BIM/SAM_BHoM#12 merged as `ab92981d460fdadb91ee942bef5aebaf39f8e6cd` (merge commit pinned to approved head `ae241d7991be0b37c4c69f018c2d7456b2d9f4e8`; base `sow/2026-Q4` `c8392c8c9f1880efde3baa63a9054102856ec9ca`; validated content `b6f1fb513361845370a44ebab19bc9f6686cd347`). Owner-authorized 2026-10-12 after an independent review (`AGENT_ROLLOUT_REVIEW_2026-10-12.md`, local to the owner's workspace, not committed).
- Docs only: AGENTS.md, CLAUDE.md, plus the rollout record `documentation/Agent-Continuity-Rollout-Q4.md`. No product code, build, workflow, dependency pin or tool changed; this closeout is the only `PROJECT_PROGRESS.md` change.
- Validation: local documentation checks and commands are in `documentation/Agent-Continuity-Rollout-Q4.md` (`git diff --check`, file scope, UTF-8/LF/no BOM, import). Hosted checks at the approved head: build success (run 38257907699); spdx success (run 38257907941). Dependency selection: dependency clones in the build log: SAM @ sow/2026-Q4.
- Cleanup: remote docs/agent-instructions-rollout-q4 deleted with an expected-SHA lease on ae241d7991be0b37c4c69f018c2d7456b2d9f4e8 after confirming it is contained in sow/2026-Q4 and no open PR uses it as head or base; the local branch and its worktree are preserved (worktree in use). Other branches, worktrees and the frozen quarters were not touched.
- Remaining gaps: no agent-client behaviour or token benchmark has been run.
- Exact next step: Continue from the shared `AGENTS.md`. Open item carried from the pilots: verify on each installed agent client, in a fresh Q4 session, that it follows the instructions without loading the full progress history, and record the result.

## Icon migration closeout — 2026-10-11

- [SAM_BHoM#11](https://github.com/SAM-BIM/SAM_BHoM/pull/11) merged as `2919d7aa229e64d527095d2f513ab5ed4c36009c`; owner authorized merging after green/safe validation. Feature branch preserved.
- Completed frozen SAM#179 glyph/palette/badge migration; component GUIDs, APIs, namespaces, metadata and behavior preserved. Icon resources, manifests/generation kit, token assignments and PR validation record changed; no unrelated production refactor.
- Fresh local `Release` build PASS; source guard 3 token swaps / 0 non-icon C# changes (standard SPDX headers and additive resource properties excepted); 3 resource references / 0 errors. Final-head GitHub checks passed before merge. Available regression test results are recorded in `documentation/Icon-Migration-Validation-2026-10-11.md`; hosted Rhino smoke is not claimed as a fresh pass.
- Revit-family additional builds: 2025/2027 passed where applicable. OCCT native build and native integration cases were not required for resource-only changes; skips remain documented.
- Remaining: no known blocker for this merged icon PR. SAM_Building and separate local test/environment failures elsewhere remain tracked in the organisation audit; unrelated PR9 is not merged by this task. All network operations target SAM-BIM; historical external integration/attribution text is unchanged.
- Exact next step: owner visual review of merged icons in the installed host, then continue other work from current Q4. No installer/submodule repin is included in this closeout.


## Branch

`sow/2026-Q4` - bootstrapped 2026-10-06 from `master` `c734297b`. Frozen Q3 record: `sow/2026-Q3` @ `203e0fc7` (not modified).

## Last updated

2026-10-06 (Q4 icon-redesign pilot migration).

## Current status

Q4 branch cut from `master` `c734297b`, which is the exact commit pinned in SAM_Deploy's frozen Q3 baseline (`v20261006.1`). Bootstrap added only internal docs (this file, `AGENTS.md`). No product source changed. No Q4 product work has started.

## Q4 priorities

Not yet set by the owner. Record them here at the first Q4 planning pass. Known carry-over work is listed below.

## Known carry-over work

- **SAM Grasshopper icon redesign - PR #9** (`feature/sam-gh-icon-redesign` @ `98edb268`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`41423ff`, `8619739`, `067ac63`, `98edb26`) on top of Q3 commit `9f0af877`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 10 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `206cc05d` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed. **Update:** pilot-migrated; replacement Q4 PR SAM_BHoM#11 (see the pilot migration section); this old PR stays open for now.

## Repository-specific next steps

- Await Q4 planning. Open PRs for Q4 work against `sow/2026-Q4`.
- Follow the continuity convention in `AGENTS.md` for every PR and closeout.

## Decisions / assumptions

- Q4 base is `master` `c734297b`; the internal files were recovered from `sow/2026-Q3` into this branch only, never onto `master`.
- Q4 history intentionally does not contain the Q3 branch history (the maintained `master` is the promoted Q3 line, which is not a descendant of `sow/2026-Q3`); the frozen `sow/2026-Q3` branch is the permanent record.
- Historical Q2/Q3 content below is kept as evidence; its branch names, SHAs and next steps describe Q3 and are not current instructions.

## Validation

- Bootstrap verified 2026-10-06: `sow/2026-Q4` was created at exactly `c734297b` and the push was a normal (non-forced) branch creation.

## Issues / blockers

- None at bootstrap.

## Next step

- Owner to set Q4 priorities; then start the first Q4 task from this branch.

## Q4 operational cleanup (2026-10-06)

- Reviewed every active Q2/Q3 reference in this repository on `sow/2026-Q4` (workflow branch filters, dependency-branch resolution, `.gitmodules`/validation, docs). Historical Q2/Q3 mentions (feature documentation records, the frozen Q3 section below) are intentionally unchanged.
- Changed (`206cc05`): removed the dead `$candidates += 'sow/2026-Q2'` fallback from the dependency-branch resolution in `.github/workflows/build.yml`. No dependency repository has a `sow/2026-Q2` branch, so the entry never matched and resolution already fell through to the default branch; behaviour is unchanged (PR head ref, current sow ref, then the dependency's default branch) and no per-quarter edit is needed.
- Checked, no action: the `github.repository_owner == 'SAM-BIM'` build guard (intentional; its comment names HoareLea only to explain why the guard exists), CODEOWNERS (SAM-BIM owners), and workflow secrets (no HoareLea-named secret). The local `upstream` (HoareLea) remote is preserved.
- Carry-over: **SAM Grasshopper icon redesign - PR #9** (`feature/sam-gh-icon-redesign` @ `98edb268`, open, base `sow/2026-Q3`, not merged). Analysed 2026-10-06: the branch carries only its own 4 icon-only commits (`41423ff`, `8619739`, `067ac63`, `98edb26`) on top of Q3 commit `9f0af877`. Those commits are not reachable from `sow/2026-Q4` (Q4 is built on the promoted `master` line), so a plain retarget would list 10 commits. Replaying exactly those commits onto `sow/2026-Q4` @ `206cc05d` is conflict-free (verified commit-by-commit with `git merge-tree`; identical to the net-diff merge). Planned action: rebase-onto Q4 as a new branch + PR, then close this one; owner-approved controlled task, not yet executed.
- Full cross-repository record, migration table and owner decisions: `SAM_Deploy:sow/2026-Q4` `PROJECT_PROGRESS.md`.

## Q4 icon-redesign pilot migration (2026-10-06)

- Old PR: SAM-BIM/SAM_BHoM#9 (`feature/sam-gh-icon-redesign` @ `98edb268`, base `sow/2026-Q3`) - **preserved, open, untouched**.
- New branch `feature/sam-gh-icon-redesign-q4` cut from `sow/2026-Q4` @ `00cb6c4f`; new PR **SAM-BIM/SAM_BHoM#11** (base `sow/2026-Q4`), feature head `9e727156`. **Not merged.**
- Replayed (old -> new, `cherry-pick -x`): `41423ff`->`f0ee9d0`, `8619739`->`1fd59b0`, `067ac63`->`f372fb9`, `98edb26`->`7e284d6`; plus one new docs commit `9e72715` pointing the PR record at the new PR. No Q3 history imported.
- Verified before push: result tree identical to the net-diff merge of the old feature onto Q4; Q4 feature diff has the same `git patch-id`, file set, numstat and blobs (all PNGs) as the old PR's feature diff; no workflow/`.gitmodules`/`AGENTS.md`/`PROJECT_PROGRESS.md` changes. Inherited from the old commits (identical in both diffs, not fixed): `git diff --check` trailing-whitespace notes in generated `Resources.Designer.cs` and `review/REVIEW.md`.
- Validation: `tools/check_source.py origin/sow/2026-Q4` OK, `tools/check_assemblies.py` OK, local `dotnet build SAM_BHoM.sln -c Debug` 0 errors; PR CI `build` and `spdx` green.
- Next: owner decides whether/when to close the old PR; merge remains the maintainer's call.

---

# Historical record - 2026-Q3 (frozen)

Source: last revision of the file on `sow/2026-Q3`, commit `05ce06d` (the file was removed from the Q3 tip by `203e0fc`; `sow/2026-Q3` tip is `203e0fc7`). Preserved verbatim except that heading levels are shifted down one. Everything below describes Q3 and is not a current instruction.

## Project Progress

### Branch
`sow/2026-Q3`

### Last updated
2026-09-22 - app.config cleanup merged

### Current status
Part of the repo-family .NET Framework `app.config` cleanup: base [SAM#126](https://github.com/SAM-BIM/SAM/pull/126) plus 17 sibling PRs, all merged into `sow/2026-Q3` on 2026-09-22 (SAM first), with their branches deleted.

### Completed
- [SAM_BHoM#7](https://github.com/SAM-BIM/SAM_BHoM/pull/7) merged as `26eba32d`: removed dead .NET Framework `app.config` files.

### Decisions / assumptions
- Every project here targets `netstandard2.0` or `net8.0(-windows)` and is an `OutputType Library`. Library `.dll.config` files are never read at runtime (only the host `Rhino.exe`/`Revit.exe` config is), so the net472-era binding redirects, `<supportedRuntime>` and `loadFromRemoteSources` were inert. They only emitted stale `.dll.config` files into `build/` and `%APPDATA%\SAM`.
- No `ConfigurationManager`/`AppSettings` use in the repo; deleted files held binding/runtime config only.

### Files changed
- `Grasshopper/SAM.Analytical.Grasshopper.BHoM/app.config` (deleted)

### Validation
- Before merge, full `BuildAlls_v4.bat` (Debug Restore;Clean;Rebuild of every repo, starting from an emptied `%APPDATA%\SAM`): exit 0, 0 errors. The redeployed `%APPDATA%\SAM` has no `SAM.*.dll.config`.
- CI on the PR: build + spdx pass.

### Issues / blockers
- None known for this cleanup.

### Next step
- None for this cleanup. Continue with the next planned task on `sow/2026-Q3`.
