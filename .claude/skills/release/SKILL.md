---
name: release
description: Cuts an eitri release. Closes the open backlog series, dates the changelog section, moves the series file, and commits.
disable-model-invocation: true
---

# Release

Follow the release procedure of the `ops:changelog-standard` skill and the series rules of the
`ops:backlog-standard` skill. Load both first. In eitri:

- Mode: batch. The version lives only in `CHANGELOG.md` and the backlog README; there is no
  manifest to bump.
- Gate: `just check-all`.
- Commit: `chore: release v<version>`. No tag, no push.
