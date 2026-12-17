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

*None recorded yet.*

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

*None yet.*

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
