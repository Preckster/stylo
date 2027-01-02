# This repository is a fork of Stylo

This is **not the Stylo project**, and it is **not affiliated with it**. It is a
fork of [`servo/stylo`](https://github.com/servo/stylo), kept so that the browser
in [`preck-dev/project-sisu`](https://github.com/preck-dev/project-sisu) can use
style features that Stylo does not yet give to Servo. If you want Stylo, use
Stylo: <https://github.com/servo/stylo>.

## Licences

Stylo's licence applies here unchanged: the Mozilla Public License 2.0. Stylo's
authors keep the credit for their work: its history is in this repository as it
was. Our own changes are offered under the same licence.

## Branches

- `preck-main` is the default branch. It holds Stylo up to the commit
  `5ed9f7b408cc` of Stylo, with our commits on top. It started at
  `c8875e6aa6cd8b83afc1677fa6834c932b96d886`.
- The branch only moves forward: no forced pushes and no deletion, so that every
  commit that the browser has pinned stays reachable.
- A newer Stylo comes in when the browser moves to a newer Servo: by a merge
  commit, or, where Servo's Stylo has been rebased and cannot be merged, by a new
  branch from Servo's revision with our topics cherry-picked onto it.

## Rules for changes

- A change reaches `preck-main` only through a pull request in this repository,
  reviewed before it is merged with a merge commit.
- **One topic per change.** A topic has a short name, and every commit of it
  starts its subject with that name in square brackets. Every commit is signed
  off (`git commit -s`).
- Edits to Stylo's own files are kept small: no reformatting, no renaming, no
  moving, no refactoring.
- A commit that starts or ends a topic changes that topic's row below.
- Nothing is opened, commented on or reacted to in any repository of the Servo
  project from here, and nothing is offered to it, unless the owner of this
  repository has decided so.
- `git log --oneline 5ed9f7b408cc..preck-main` lists our changes.

## Topics

| Topic | What it does | Why we need it | Issue in the browser | When it can go |
| --- | --- | --- | --- | --- |
| `preck` | Adds this file. | So that nobody mistakes this repository for Stylo. | None. | Stays. |
| `line-clamp` | Gives Servo the shorthand `-webkit-line-clamp`, the property `-moz-box-orient` with its alias `-webkit-box-orient`, and the computed-value adjustment that turns a clamped `-webkit-box` into `flow-root`; all three were for Gecko only. A `-webkit-box` does not count as an item container, so its inline children stay inline, as in Firefox. `display: -webkit-box` is on by default (`layout.css.display-webkit-box.enabled`). The unprefixed `line-clamp` stays off, as in Firefox. In Servo's build `-moz-box-orient` is kept in the `Box` style struct (`servo_struct` in `longhands.toml`), so that `ComputedValues` keeps its size. | A page cuts a long headline after a number of lines only with these declarations. | preck-dev/project-sisu#664 | When Stylo parses these for Servo. |
| `container-units` | Parses the container query length units (`cqw`, `cqh`, `cqi`, `cqb`, `cqmin`, `cqmax`) for Servo, which were for Gecko only. Without a query container they resolve against the small viewport, as the specification says. In `font-size` and `font` they are parsed only when `layout.css.container-queries.enabled` is on: without it pages that size icons and labels by a small container got them hundreds of pixels large from the viewport. Layout has no size for a `container-type: size` container yet: a `font-size` that needs an axis of one is inherited, not taken from further out or from the viewport. | A page sizes its videos with `calc()` around `100cqw`; without the unit the videos took their own size and the page never played them. | preck-dev/project-sisu#850 | When Stylo parses these for Servo. |
| `box-flex` | Gives Servo the property `-moz-box-flex` with its alias `-webkit-box-flex`, which was for Gecko only. In Servo's build it is kept in the `Box` style struct, like `-moz-box-orient`. | Without it the items of a `-webkit-box` cannot grow or shrink, as old pages expect. | preck-dev/project-sisu#1648 | When Stylo parses this for Servo. |
| `animation-removal` | For Servo: an element (also `::before` and `::after`) is cascaded again when a CSS animation is taken away, so it does not keep the animation's last value. A canceled animation that had already ended says so (`canceled_after_end`), for no `animationcancel` to be sent. | Parts of pages stayed half transparent or out of place. | preck-dev/project-sisu#2194 | When Stylo does this. |
| `background-position-damage` | A change of `background-position` in a layer that has no `background-image` asks for no repaint. The computed style still changes, so a child that inherits the value is repainted. | A page animates the position of a layer that it has no image for, and the browser built the same display list again for each frame. | preck-dev/project-sisu#1925 | When Stylo's damage leaves out a position that no layer uses. |
| `has-host` | `:has()` matches a featureless shadow host when its compound holds `:host` (`:host:has(a)`), looks into the shadow tree for it, and invalidation goes from there up to the host. The embedder names the first element of a shadow tree (`first_element_child_in_shadow_tree`). | Components style themselves by what they hold in their shadow tree. | preck-dev/project-sisu#2202 | When Stylo matches `:host:has()`. |
| `has-host` | The relative invalidation map says whether a selector list inside `:has()` holds a sibling combinator (`sibling_combinator_in_list`). | The embedder restyles later siblings only then; doing it for every `:has()` cost about 15 % on a page with 500 such rules and a `.card + .card` rule (the 500 rules alone: +0.4 %). | preck-dev/project-sisu#2202 | When Stylo invalidates these by itself. |
| `has-host` | For Servo, `:read-only` depends on the `READWRITE` state bit, the only one Servo sets. | The style did not follow when a field became read-only. | preck-dev/project-sisu#2202 | When Stylo does the same, or Servo sets `READONLY`. |
| `has-read-only` | For Servo, a compound with `:read-only` inside `:has()` is also looked up by its type, or for any element, as a negation is. | An inserted or removed read-only element has no state bit, so `:has(> :read-only)` did not follow. | preck-dev/project-sisu#2202 | When Stylo finds state dependencies by an absent bit, or Servo sets `READONLY`. |
| `container-rule` | Parses the `@container` rule and the `container` shorthand for Servo, which were for Gecko only, when `layout.css.container-queries.enabled` is on (off by default). | Without it the browser cannot have size container queries: every `@container` rule is dropped. | preck-dev/project-sisu#2176 | When Stylo parses this for Servo. |
| `container-rule` | A style says whether a size query of `@container` was asked about its element or one of its eager pseudo-elements (`DEPENDS_ON_CONTAINER_SIZE_QUERY`), also where the answer keeps the pseudo-element away. | A new size of a query container then styles only these elements and those with container units again, not its whole subtree. | preck-dev/project-sisu#2195 | When Stylo tracks this itself. |
| `animation-names` | For Servo: each name in `animation-name` is looked at when the style changes, also those after one that already runs. A finished animation is kept while its name is in the style, also without `animation-fill-mode`, and one that `finish()` of script finished stays finished. | Without it `a` changed to `a, c` never starts `c`, a change to the second or a later animation is not taken, and an ended animation can start again at a change of style. | preck-dev/project-sisu#2208 | When Stylo does this itself. |
| `animation-restart` | For Servo: `::before` and `::after` of an element with `display: none` run no animations or transitions, and their animations start anew when the element is shown. The list of an element's animations follows the order of the names in `animation-name`, so that the later name wins. | Without it the pseudo-elements never animate again after the element was hidden, and in `c, a`, where `a` already ran, `c` wins. | preck-dev/project-sisu#2227 | When Stylo does this itself. |
| `part-lang` | For Servo: `:lang()` is taken after `::part()`, as Stylo does it for Gecko. | A page styles a part of a component by the language it is in; the rule was dropped. | preck-dev/project-sisu#2239 | When Stylo takes it for Servo. |
| `modal-fullscreen` | For Servo, `:modal` depends on the `MODAL` and the `FULLSCREEN` state bit. A pseudo-class goes into the bucket of the rare ones only when all of its states are rare. | A fullscreen element did not match `:modal`. The embedder matches `:modal` by either bit. | preck-dev/project-sisu#2202 | When Servo sets `MODAL` for fullscreen elements. |
| `pointer-events` | Takes the SVG values of `pointer-events` (`all`, `visible`, `painted` and the others) for Servo, which dropped them. Layout only asks whether the value is `none`. | A page gives a menu button its clicks back with `pointer-events: all` under a parent with `none`; the menu did not open. | preck-dev/project-sisu#2377 | When Stylo parses these for Servo. |
