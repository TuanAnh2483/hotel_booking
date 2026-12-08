# Release checklist — v1.0.0

[README](../README.md) · [Changelog](../CHANGELOG.md) · [Release notes](../RELEASE_NOTES_v1.0.0.md)

## Preparation

- [x] Preserve existing Git history.
- [x] Align Maven, npm and package-lock versions.
- [x] Prepare changelog and release notes.
- [x] Add project version and GitHub release links to README.
- [x] Inspect CI on the pre-preparation main revision.

## Verification before publication

- [x] Resolve integration-test setup foreign-key errors in the [observed failing CI run](https://github.com/TuanAnh2483/hotel_booking/actions/runs/48129951186).
- [x] Default backend CI build and test (Docker-backed PostgreSQL integration tests included): [backend CI run](https://github.com/TuanAnh2483/hotel_booking/actions/runs/48139836404) on `a91c244` — 191 passed, 2 skipped.
- [ ] Run full backend Maven verification on the final release candidate with Docker available.
- [ ] Include concurrency-tagged tests explicitly.
- [ ] Run frontend lint, build and Playwright scenarios.
- [ ] Complete a live-backend smoke test with dedicated non-production accounts.
- [ ] Validate payment session, duplicate webhook, amount mismatch, expiry, reconciliation and refund scenarios in a safe test environment.
- [ ] Re-run k6 if publishing performance claims; retain raw output with the tested commit.
- [ ] Verify README links and Mermaid rendering.
- [ ] Review environment templates, secrets handling and fresh/legacy database migration behavior.
- [ ] Record the exact tested commit and the acceptance scope.

## Publish

After acceptance, update the release status in README and release notes and set the changelog release date. Commit those updates before tagging. Use the latest accepted main revision, not an untested commit.

From a clean local clone:

```bash
git checkout main
git pull --ff-only origin main
git status --short
git fetch --tags origin
git tag -a v1.0.0 -m "VLU Hotel Hub v1.0.0"
git push origin refs/tags/v1.0.0
```

Use [GitHub Releases](https://github.com/TuanAnh2483/hotel_booking/releases/new) to publish the release from the existing tag, or use GitHub CLI (authenticate first):

```bash
gh release create v1.0.0 --verify-tag --title "VLU Hotel Hub v1.0.0" --notes-file RELEASE_NOTES_v1.0.0.md
```

If the tag already exists, stop and inspect it rather than overwriting it. If acceptance is incomplete, use a prerelease with its own matching version metadata and tag instead of mislabeling the stable milestone.

- [ ] Confirm the published release points to the intended commit.
- [ ] Confirm the release and source download links work.
- [ ] Record any remaining known limitations.

Future releases: increment version metadata and the changelog, verify the candidate, and tag the accepted commit. Never rewrite historical release tags to include later fixes.
