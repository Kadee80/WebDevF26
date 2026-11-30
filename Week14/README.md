# Week 14: GSAP

Two classes of animation, and the last new material of the semester.

## Class notes

- **Tuesday:** [GSAP: animating with JavaScript](../Week13/GSAP/README.md).
  Tweens, eases, staggers and timelines. *(The notes live in the Week 13 folder
  with the examples. The class moved, the file did not.)*
- **Thursday:** [ScrollTo](GSAP_ScrollTo/README.md) and
  [ScrollTrigger](GSAP_ScrollTrigger/README.md). Scrolling the page smoothly,
  and animating because of the scroll.

## What you need

One script tag, and nothing to install:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
```

Thursday adds one more tag per plugin. **GSAP is completely free now**,
including every plugin, so ignore anything you find online about memberships
or paid tiers.

## Why this, this late

Because it goes straight into your final project, and because the ideas are
not really about GSAP.

A timeline is a sequence you describe instead of a set of delays you calculate.
A trigger is a position you name instead of a scroll handler you write. Both
are the same move you have been making since Week 10: say what you want, and
keep the thing that decides separate from the thing that happens.

## Restraint is part of the grade

Everything this week is easy to overdo. One considered animation reads as
design. Six reads as a demo, and on a slow phone it reads as a broken page.

Thursday's notes end with a `prefers-reduced-motion` media query. It is three
lines, it is the most professional thing in this week's material, and almost
nobody does it.

## Homework

[HW.md](HW.md). **Final presentations are Thursday 10 December**, and
submissions are due Friday 18 December. That deadline matters more than
anything on this page.

The animation work is small and deliberately so: one timeline, reveals on one
section, a smooth nav. Put it in your final project rather than in a practice
file.

## Also in this folder

Reference material, not on this week's schedule:

- `Boostrap_Gallery/`: Bootstrap layouts and grids, with notes.
  `Bootstrap_Components/` is the follow-on and has no written notes yet.
- `GSAP_Splash/`, `GSAP_FlyingGoats/`: two older GSAP demos. They are written
  in jQuery and GSAP version 2 syntax (`TweenMax`, `Power2.easeIn`), which
  still runs but is not how you would write it today. Worth a look for the
  effects, not for the code style.
- `JQ_MixItUp/`: a jQuery filtering plugin.
- `CSS_SPECIFICITY.md`: still the answer to "why is my CSS not applying".

---

New to the repo? Start with [SETUP.md](../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../TROUBLESHOOTING.md).
