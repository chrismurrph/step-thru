# step-thru - Project Summary

A small open-source Clojure library: **"Demo PWs", a runbook for the UI.** It turns any
Playwright test into a live demonstration that a person steps through. Each step shows a
caption, Space goes on, Escape stops.

It came out of fulcro-app's Playwright harness (`playwright.session`, the `step!` / `demo!`
forms). The plan and its reasons are in `~/programs/PW_DEMO_LIBRARY.md`.

## Layout

| Path | What |
|---|---|
| `/src/step_thru/core.clj` | The core: `step!`, `event!`, `tap!`, `demo!`, `remove-overlay!`. Interop only, no imports |
| `/src/step_thru/record.clj` | `record!`: runs a demo with auto-advance in a fresh context that records video. Imports Playwright |
| `/test/step_thru/core_test.clj` | Headless Chromium tests |
| `/README.md` | The public face: pitch, example, options |

## Design

- **No app knowledge.** The caller passes the page (`:page`, a `Page` or a fn returning
  one), the vars to wrap (`:vars`) and an optional `:on-phase` callback. fulcro-app uses
  `:on-phase` to write the marker file that mdserve's dashboard reads.
- **Playwright is the caller's dependency.** The library reaches the `Page` by interop
  only, so it pins no Playwright version. The `:test` alias brings in Playwright 1.58.0.
- **One global "running demo" atom.** `step!` is a no-op while it is nil, so tests carry
  `step!` captions permanently.
- **Two uses of one script.** A person steps through it (Space, Escape), or `record!`
  runs it with `:auto-advance-ms` and saves a video for user docs. With auto-advance there
  is no "press SPACE to begin" step and no finished caption.
- **Video resolution is the viewport's.** Playwright records at 1x: a larger
  `recordVideoSize` only pads the frame with grey (checked 2026-10-30). So a phone video
  is 390 × 844.
- **What a caption can show** (all page-side, injected with the overlay): its own height per
  step (`:at`), coloured marked labels with an arrow, ▲ or ▼, toward the control whose text
  matches (`:marks`), a red circle where each tap lands, held for as long as the press
  (`tap!` holds 0.7 seconds), and `event!` captions for things outside the software (brown,
  italic, no arrows, 1.5 times as long). The README describes each one.
- **Page-side names** are `#step-thru-overlay`, `#step-thru-caption`,
  `window.__stepThruState`, `window.__stepThruListener`, `window.__stepThruRoot` and
  `window.__stepThruRender`.
- **Looking back.** The running demo keeps every caption shown so far (`:history` in the
  `active` atom) and passes the list to the page at each step, so a page navigation cannot
  lose it. The page holds `history` and `view` in `window.__stepThruState`; Left and Right
  move `view` and redraw with `window.__stepThruRender`. Space sets `advance` only when
  `view` is the last caption.
- **The caption is invisible to locators.** It lives in a closed shadow root on
  `#step-thru-overlay` (`window.__stepThruRoot` is the only handle), so a test's text
  locator never matches a caption that repeats the words it is looking for. Reach the
  caption through `window.__stepThruRoot.getElementById('step-thru-caption')`.

## Tests

`clojure -M:test` from the repo root. A script in the test page plays the presenter: it
records each caption as it starts to wait, then sends a real keydown (Space, or Escape on
the caption named in `window.__abortOn`). Playwright prints a host-dependency warning on
Fedora; it does not affect the run.

## Users

- **fulcro-app**: switched over 2026-10-30, as a git dependency. `playwright.session`
  keeps an adapter `demo!` that passes its page, its default vars and an `:on-phase` hook.
- **POSES**: since 2026-11-07, in the `:pw` alias. `/src-dev/playwright/how_to.clj` records
  user-doc videos from captioned journeys, on an Android phone 360 wide.
