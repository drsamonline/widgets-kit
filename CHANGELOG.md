# Changelog
## 1.3.0 — 2026-11-22
### Added
- `W.joystick({ size, deadzone, label })` — an on-screen stick for a touch game, the one
  game control this kit was missing. It returns `{ el, knob, vector(), set(x, y), reset(), on("change") }`,
  with each axis in -1..1.

  Five rules, each a bug that ships on a phone and never on a desktop:
  - a **dead zone** with the output **renormalised** past it (a raw magnitude outside the
    zone makes the stick jump from 0 to 0.15 the instant the thumb leaves the ring);
  - the knob is clamped to the radius and the vector to 1 (sliding a thumb off the pad must
    not run the character at triple speed);
  - **every exit releases** — `pointerup`, `pointercancel`, `pointerleave`,
    `lostpointercapture` and the window's `blur` — because a pad that listens only for
    `pointerup` on itself stays stuck when the finger lifts over the edge;
  - the **rect is read on press**, not at construction, so a pad built before layout or
    after a rotation does not pull to one side;
  - the **arrow keys and WASD drive the same vector**, so one control serves a desktop and
    a player who cannot use a thumb.

### Verified
- 14 new assertions, **220 total, 0 failed**: neutral at rest, active-but-neutral at the
  centre, zero inside the dead zone, no jump just outside it, full deflection at the edge,
  clamping past the edge, release on up / leave / cancel, the change events, the keys, and
  `set()` clamping to a unit vector.

## 1.2.0 — 2026-11-14
### Added
- `W.buttonCss({prefix})` — the opt-in stylesheet the kit never shipped, because the
  caller styles the classes. It pairs every filled button with its own label variable
  (`--w-on-primary`), which is the pair eighteen fleet pages got wrong: a label pinned
  to white on a surface that flips to near-white reads at 1.16:1.
- The kit still ships no CSS on import. `buttonCss()` returns a string; injecting it is
  the caller's decision.

### Verified
- 4 assertions on the stylesheet: the primary rule binds its own label variable, no
  literal white, custom prefix honoured
## 1.0.0 — 2026-11-09
### Added
- 37 components with no CSS: button, actionIcon, actionIconGroup, copyButton, segmented; text, tag, avatar, groupAvatar, icon, image, list, accordion, empty, skeleton; alert, badge, progress, spinner, result, modal, drawer, toast; tooltip, popover, dropdownMenu; tabs, pagination, breadcrumb, steps; block, grid, divider, scrollArea, header
- modals trap Tab, restore focus and close on Escape and backdrop; menus close on outside click; keyed lists reuse nodes

### Verified
- 152 assertions
- 74 files across 22 repos hand-roll a modal, 6 of 10 sampled apps hand-roll tabs

PolyForm Noncommercial 1.0.0. (c) 2026 Dr Sohil Momin.
