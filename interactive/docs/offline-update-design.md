# Offline access in Linear Algebra V2

Uses the [shared verified offline/update protocol](https://github.com/snowch/cuda-cpp-lab/blob/main/docs/offline-update-design.md). The only added header control is the App status/offline icon. Existing lessons, layout, navigation, runner controls and saved-work keys are preserved.

Save offline copy verifies every lesson and dependency by byte length and SHA-256 before reporting readiness. This includes optional Python, its pinned local packages, fonts, charts and worked examples. External documentation links require internet. Online visits remain current; checking versions does not download the course. Update offline copy stages a complete release and offers Restart to update. A failed/cancelled update preserves the verified previous copy and can resume.

Restart requires every open window to acknowledge a durable, read-back-verified snapshot. Active runs, file reads, text composition and unavailable storage veto restart. Preserve settings, code, notes, progress, genuine output and figures; restore without executing Python. Runtime-file failures use a persistent recovery dialog; Python exceptions stay with the editor. Removing course files preserves learner work and other apps.

Publication verifies the downloaded artifact, retains immutable releases and legacy aliases for open pages, and excludes the deployment marker from the promised offline files. Scope is this course's Pages path; Linear Algebra V2 does not cache the original book.

Tests cover cold offline startup and unvisited lessons, real Python, edited code, saved output, interruption/resumption, A→B updates, two-window busy/storage vetoes, repair, removal, path isolation and publication integrity. Browser checks do not prove learning effectiveness or physical-device storage retention.

## Permanent compact header indicator

The existing **Offline** action remains a single-line label and a 24px
icon, with at least a 48px target. Match the Pico reference: a lower-right
15px circular badge, 2px surface border, 11px glyph, offset −5px/−3px.
Use a green tick (#176b5b) only for a verified saved offline copy (current or earlier version) or a verified consented update ready after restart;
blue activity (#175cd3) for real preparation, verification or transfer;
grey dash (#52616b) for a copy not yet saved; red exclamation (#b42318)
for unavailable offline access, terminal download failure or a copy needing
repair; amber pause (#946200) for a genuinely interrupted, resumable transfer only when no verified offline copy remains.
An explicitly cancelled first download is not a runtime failure. The separate
existing upper-right update dot reports update availability without
overwriting the current-copy status. An online freshness-check failure,
ordinary Python error, successful run or execution stop does not change
offline readiness. Actual program state and recovery stay in the experiment.
Keep the same button action and accessible name, with a polite status
announcement and the detailed native dialog. Shapes supplement colour;
activity stays static under reduced motion. Do not introduce a header
runner where no runner control exists. Verify real save, interruption,
failure, recovery, keyboard and narrow-theme layouts in browser tests.

A verified earlier copy is still ready while a different online release is
open, including when the new transfer is paused or fails verification. The
green badge and accessible announcement identify that earlier copy; the
existing dialog retains the error and recovery details. A prepared, verified
update with offline consent is ready after restart and labelled accordingly.
Blue still represents active transfer/verification; a paused update with a
verified copy keeps green and announces the pause separately.
