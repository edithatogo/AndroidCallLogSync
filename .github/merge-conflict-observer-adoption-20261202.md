# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/AndroidCallLogSync` on `main`, starting from commit
`4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e` (tree `014eb619766f71c471ed7482668dc0fead26f65e`).
This is the repositories-with-other-open-PRs rollout cohort; that retained census
classification is not a fresh assertion that every current PR is conflict-free.

This fork-specific source observer leaves the Android application, Gradle configuration, permissions, transport headers and payload fields unchanged. It does not access call histories, contact a receiving endpoint, execute the app or publish a release.

Both the reusable workflow reference and `standards_revision` select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`.
The selected `.github/workflows/reusable-merge-conflict-reconcile.yml` has Git blob
`8f05c4e0f48445c1c45da0027a9f3541a2dd49f2` and SHA-256
`6d88a693cd681cbe03b426679deb68c1b780948c87e8467931eca636a46c90a4`.

The caller grants only `contents: read` and `pull-requests: read`, with no local
checkout or steps and no inherited secrets. The shared job checks out its fixed
central source with credential persistence disabled. It may acquire bounded
public Git objects and construct at most two isolated proposals per invocation;
its actual job timeout is 12 minutes. Repository/PR writes, merges, model
execution and automatic acceptance are not authorized.

PR events, pushes to the actual default branch, eligible workflow wake-ups,
daily checks and manual invocation request reconciliation. The self-loop guard
excludes the three central reconciliation workflow names. Serial GitHub
concurrency may coalesce pending events; it does not guarantee an independent
run for every event.

## Ownership and qualification

The complete current open-PR file lists were checked: #5 (`6c126342c260`).
Neither new path overlaps those PRs. No existing workflow, native source,
shared governance file, setting or test gate is changed.

The proposed caller passed actionlint 1.7.12 and Zizmor 1.31.1 with
`--offline --persona pedantic`. Exact canonical source/caller checks and 16
negative controls rejected altered source refs/inputs, write permissions,
inherited secrets, caller execution, unbounded timeouts, weakened serialization
or event guards, wrong branches, duplicate YAML keys and unsafe shared checkout
settings. The actual shared source bytes and 12-minute bound were verified.
The exact two-file additive diff and whitespace are checked before handoff.

The documented Android toolchain declares compile/target SDK 32, minimum SDK 26, Android Gradle plugin 7.2.2 and Java 8. Gradle build/lint, emulator/device permission and delivery checks were not run for this workflow-only addition. No Android runtime or endpoint qualification is claimed. The existing privacy workflow and final proposed-head checks remain required.

## Integration

- [x] Prepare the reviewable caller and source qualification evidence.
- [ ] Recheck the current base, path ownership and applicable checks on the published PR.
- [ ] Integrate through the normal repository process after required checks pass.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this new caller. No installation on a user computer or upstream
fork is implied. Existing application, data, release and security owners retain
their authority.

## Applicable source context

[README.md](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/README.md)

[CONTRIBUTING.md](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/CONTRIBUTING.md)

[PRIVACY.md](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/PRIVACY.md)

[build.gradle](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/build.gradle)

[app/build.gradle](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/app/build.gradle)

[.github/pull_request_template.md](https://github.com/edithatogo/AndroidCallLogSync/blob/4f87197dda7071ab0f7f5f1b4fe65e9e9de2a48e/.github/pull_request_template.md)
