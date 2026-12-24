# Changelog

Autopilot Jump Zero for EveJS 261223.2. Only the current release is documented here; older releases remain available on the repository's GitHub Releases page.

## 261223.2.0 - 2026-12-24

**EveJS 261223.2 release, version aligned with the EveJS version.**

- The mod's version is now `261223.2.0` for EveJS 261223.2. `compatibility.evejsVersions` lists only `261223.2`; install older server versions with the previous releases on GitHub.
- Compatibility re-checked against EveJS 261223.2: both seams are reported `vanilla` / `ok` by `lib/sourceTransforms.js` `inspect()`, `lib/viability.js` passes 4/4 and the suite is 36/36.
- `warpTargets.js` is unchanged in content (line endings now LF). `beyonceService.js` has unrelated dungeon / mercenary / signature-bookmark additions; the owned autopilot handler seam is untouched and still matches.
- In-game test passed on the live 261223.2 server (operator confirmed, 2026-12-24).
- Docs: README simplified to the short user guide + Discord release post; HOW-IT-WORKS stays the detailed agent/maintainer reference; the extra installer README retired.
- No behaviour change in this release, no server source edit.
