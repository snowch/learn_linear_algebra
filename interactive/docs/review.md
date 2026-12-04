

## Offline access review

Added only a header App status icon and the offline save/update/recovery flow. Learners choose Save offline copy before disconnecting; readiness follows verification of every promised byte, including optional Python. Opening status or checking versions does not run examples or download the whole course. Existing reading order, prerequisites, experiments, controls, navigation and storage keys remain. Modal feedback names actions and preserves earlier results. Busy work and failed storage prevent restart. See [offline design](offline-update-design.md) and regression test evidence. Learning effectiveness remains unmeasured.

Offline removal regression: a delayed pre-removal verification cannot restore a deleted copy’s ready status. The browser test holds a genuine worker STATUS reply across removal and checks the status after releasing it.

The header offline icon starts disabled and is enabled only after its dialog handlers are installed. A browser fixture delays that module and checks both states, preventing a visible but inactive first click on slow connections.

## Shared header icon controls

UX and learning-design review: compact Material 3 theme/offline actions replace header text controls; 48px targets, action labels, tooltips and focus outlines preserve discoverability and keyboard access. Existing native theme handlers, offline verification, saved work, runner controls and subject-specific links remain authoritative. The saved badge requires a verified current offline copy; an update dot identifies an offered update. Go keeps a status icon because it offers no complete offline copy. No lesson sequence, teaching claims or prerequisites change. Review phone/tablet/desktop, both themes, keyboard, storage denial and the real save/update state transitions. Functional evidence is recorded with the change; it does not establish learning effectiveness.


## Visible header labels (2026-11-26)

UX and learning-design review: retain the Material symbols and add visible
**Offline** and **Theme** labels so touch users can identify the actions without
a tooltip. The Code runner name and state, subject-specific tools, native theme
preferences and verified offline/update badges remain. Controls fit their text,
use at least 48px touch targets, and wrap on narrow screens rather than hiding
labels. No execution, lesson instructions, progress or saved-work contract changes.
The shared [course design guide](https://github.com/snowch/cuda-python-lab/blob/main/docs/course-design-guide.md#theme-and-offline-icons)
records this rule. Validation covers the built header at 320, 390, 820 and 1440px
in both themes, keyboard focus, modal opening/Escape, persistence and project-local
asset requests. Functional checks do not establish learning effectiveness.

## Compact offline status indicator

Applied repository UX and offline guidance. The next action remains the
existing Offline dialog; its real worker verification and transfer state
drive the badge. Existing reading, runnable examples, local results and
recovery are unchanged. The badge and status announcement do not add an
action, a visible text row, or a keyboard stop. Online release notices
remain distinct from verified current-copy readiness. Automated browser
regression covers cancellation, real worker registration failure and first-save hash mismatch, retry, paused
update, ready status, geometry at 320/360/390/820/1440px in both themes,
reduced motion and keyboard operation. See offline-update-design.md for the
permanent guideline. These functional checks do not establish learning
effectiveness.

### Prior-version readiness correction

Real two-release verification keeps the earlier offline copy ready while the
new online version fails byte verification or its update transfer pauses.
The accessible status identifies which version remains usable. A fresh
first-save interruption shows amber; terminal hash mismatch without a
verified copy shows red; a genuine retry returns green. Existing execution
and saved-work controls remain unchanged.
