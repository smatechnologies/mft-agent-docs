# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** OpCon MFT Agent
- **Repo:** https://github.com/Continuous-GHE/Robo-FTP (private)
- **Integration branch:** `develop`. Code there is not documented until a release contains it.
- **A release is** a tag matching `^[0-9]+\.[0-9]+\.[0-9]+(\.[0-9]+)?$`.
- **Clone:** the automation's own, at `~/src/classic-sources/Robo-FTP` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
3.13.10
3.13.9
3.13.8
3.13.7
3.13.6
3.13.5
3.13.4
3.13.3
3.13.2
<!-- release-ledger:end -->

## Baseline (2026-12-17)

The automation was installed on 2026-12-17. The newest release in the release notes is **3.13.10**. Releases up to it are in the ledger.

Nothing released is missing from the release notes.

The pages were **not** re-verified against the latest release at install; the first weekly full
check does that.

**Setup note:** Source is Robo-FTP (OpCon MFT). Release-notes headings read "OpCon MFT 3.13.10"; tags are 3.13.10.

## Upcoming on `develop`

Rewritten by each weekly full check: doc-impacting changes on `develop` that no release
contains yet. Early warning for writers, not documentation.

**2026-12-17:** none. `origin/develop` has the same tree as `3.13.10`. The three commits listed in
`3.13.10..origin/develop` (OCAG-1852 and the 2026-11-16 release-notes update) are the pre-squash
copies of changes the `3.13.10` tag already carries.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

**2026-12-17 at 3.13.10** (approximate): 238 items inventoried, 123 covered, 104 written this run, 11 still missing.
Scope: the OpCon MFT surface (install and upgrade, agent web UI and Configurator settings, sites, keys, groups,
task steps, result codes, MFT Server Console, logs). The Robo-FTP script command language, documented in the
shipped help file, was not inventoried.

Still missing:

- Task step options the agent supports, if Solution Manager exposes them (confirm in Solution Manager first): get (Search Subdirectories, File Order, Multiple Files, Minimum Size, Minimum/Maximum Age) -> `agent-task-definitions.md`
- put (Preserve Path, Temp Prefix/Suffix) -> `agent-task-definitions.md`
- decompress (Extract to a Single Directory) -> `agent-task-definitions.md`
- decrypt (Search/Replace Pattern) -> `agent-task-definitions.md`
- Create Directory server event (OpCon trigger name and ID unknown) -> `server-triggers.md`
- Events the agent sends for its own transfers (upload, download, copy, move, delete file, delete directory, append) as triggers -> `server-triggers.md`
- **Clients Online Now** window -> `server-overview.md`
- Server Console **Information**, **Administration**, **License** and **Automation** nodes -> `server-overview.md`
- Share **Invite** email -> `server-file-sharing.md`
- PGP encryption of HTTP uploads in the browser (**HTTP Upload PGP Key:**) -> `server-file-sharing.md`
- Debug Data **Export** / **Include settings?** contents -> `trouble-shooting.md`

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

- 2026-12-17 at 3.13.10: 21 pages checked, 10 corrected.
