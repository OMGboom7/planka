# NOTICE

This repository is a **modified fork** of [PLANKA](https://github.com/plankanban/planka)
(`plankanban/planka`), maintained for **internal use** within our own organization.

- Upstream project: https://github.com/plankanban/planka
- Fork origin: https://github.com/OMGboom7/planka
- Base version: v2.1.1 (upstream commit `d2b6d75`)
- Branch: `release/2.1.1`
- This fork **has been modified** by the fork maintainers. Changes are recorded in the
  git history of this branch and summarized in this file.

## Licensing

The upstream software is distributed under the **PLANKA Community License 1.1**
(the "Fair Use License") and the **PLANKA Pro/Enterprise License** for files marked
`.pe.` or otherwise designated as Pro/Enterprise. See `LICENSE.md` and the `LICENSES/`
directory, which are kept unmodified.

Use of this fork is limited to **internal use within our own organization**
(Fair Use License, Permitted Use clause (b)). It is not offered as a hosted service
to third parties and is not used for commercial gain.

## Summary of modifications

| Date | Change |
|:-----|:-------|
| 2026-10-19 | Include task list and task names in card search (server query + client list filter) |
| 2026-10-19 | Correct zh-CN / zh-TW notification template placeholder order |
| 2026-10-19 | Default board-level notification language to `zh-CN` |
| 2026-10-19 | Allow a custom CA bundle for outgoing notifications |
| 2026-10-19 | Merge the custom CA into the certifi trust store used by notifications |
| 2026-11-30 | Add this NOTICE, carried over from the `internal` branch |
