# ScrollTrigger: animations driven by the scroll

**Thursday 3 December, second half.** The last new thing this semester.

ScrollTo scrolled the page because somebody clicked. ScrollTrigger is the
other direction: **the scroll position is the input**, and things happen
because you reached them.

This is the effect behind most of the sites you have been sending me as
inspiration all semester. It is also the effect most often overdone, so there
is a short argument at the end about restraint that is part of the lesson.

## Adding the plugin

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/ScrollTrigger.min.js"></script>
```

```js
gsap.registerPlugin(ScrollTrigger)
```

Same as last hour: with plain script tags the plugin registers itself, so this
line is optional here and required the moment you move to a build tool. Keep
writing it, because it also fails better. If the plugin file does not load, a
page with `registerPlugin` stops at once with `ScrollTrigger is not defined`.
Without it you get silence, or a flood of errors, depending on the plugin.

## The sentence this class is about

**A `scrollTrigger` object inside an ordinary tween turns the scrollbar into
the playhead.**

---

## 1. Reveal on scroll

```js
gsap.utils.toArray('.reveal').forEach((el) => {
  gsap.from(el, {
    opacity: 0,
    y: 40,
    duration: 0.8,
    ease: 'power2.out',
    scrollTrigger: {
      trigger: el,
      start: 'top 80%',
      toggleActions: 'play none none reverse',
    },
  })
})
```

Take that apart, because every ScrollTrigger you ever write is this shape.

**`gsap.utils.toArray('.reveal')`** is GSAP's version of `querySelectorAll`
that hands back a real array, so `.forEach` works on it directly. You could use
`querySelectorAll` and loop the Week 9 way; this is just shorter.

**The tween itself is `gsap.from`**, exactly what you wrote on Tuesday: start
transparent and 40 pixels low, end where the CSS already puts it.

**`trigger: el`** is the element whose position we are watching. Here each
element triggers itself, which is why this is inside a loop. It can be any
element, and often it is the section a whole group of things lives in.

**`start: 'top 80%'`** reads as **"when the top of the trigger reaches 80% down
the viewport"**. Two values: the first is a place on the element, the second a
place on the screen. `'top center'` means the top of the element reaching the
middle of the screen. `'bottom 20%'` means its bottom reaching near the top.

**`toggleActions: 'play none none reverse'`** is four words for four moments,
always in this order:

| | when |
|---|---|
| `play` | scrolling down past the start |
| `none` | scrolling down past the end |
| `none` | scrolling back up past the end |
| `reverse` | scrolling back up past the start |

So this one plays on the way down and rewinds on the way back up. Change that
last word to `none` and the animation happens once and stays. Both are
defensible; pick deliberately.

### The debugging tool you will actually use

```js
scrollTrigger: {
  trigger: el,
  start: 'top 80%',
  markers: true,
}
```

`markers: true` draws labelled lines on the page showing exactly where the
start and end are. When a trigger fires at the wrong moment, turn markers on
and the answer is usually visible in about three seconds.

**Take them out before you hand anything in.**

---

## 2. A scrollspy

The second half of the demo highlights the nav link for whichever section you
are currently looking at.

This one does **not** animate anything, which is the point:

```js
gsap.utils.toArray('section[id]').forEach((section) => {
  const link = document.querySelector(
    `.spy-nav a[data-spy-link="${section.id}"]`
  )
  if (!link) return

  ScrollTrigger.create({
    trigger: section,
    start: 'top center',
    end: 'bottom center',
    onToggle: (self) => {
      link.classList.toggle('is-active', self.isActive)
    },
  })
})
```

**`ScrollTrigger.create()`** on its own makes a trigger with no tween attached.
It is a scroll position with callbacks, and you do whatever you like in them.

**`start` and `end` together** define a stretch of scrolling rather than a
single moment: from this section's top hitting the middle of the screen, until
its bottom does.

**`onToggle`** fires when you enter or leave that stretch. `self.isActive` is
true or false, and `classList.toggle(name, true/false)` from Week 11 does the
rest.

Look at what that last line is: **JavaScript adds and removes a class name, and
CSS decides what it means.** The same sentence Week 11 was about. The
stylesheet has one rule, `.spy-nav a.is-active { color: #0066ff }`, and all the
JavaScript does is decide who gets the class.

Also worth noticing: `` `.spy-nav a[data-spy-link="${section.id}"]` `` is a
template literal building a selector, and `if (!link) return` quietly skips any
section with no matching link instead of crashing on `null`.

---

## 3. The argument about restraint

Everything above is easy to overdo, and overdone scroll animation is worse than
none:

- **Content that is invisible until it animates is invisible to anyone the
  animation fails for.** If the script does not load, your page is blank. Animate
  `from` a visible state where you can, and keep the text in the HTML.
- **Reversing on scroll up gets tiring** on a long page. Often you want it to
  play once.
- **Respect `prefers-reduced-motion`.** Some people get motion sick. One media
  query, and you skip the animation for anyone who has asked their system for
  less of it.

```css
@media (prefers-reduced-motion: reduce) {
  .reveal {
    opacity: 1 !important;
    transform: none !important;
  }
}
```

That media query is the single most professional thing in this week's material,
and almost nobody does it.

## In class

- [ ] Reveals working on one section, with `markers: true` on.
- [ ] Change `start` and watch the markers move.
- [ ] Change the last word of `toggleActions` and decide which you prefer.
- [ ] The scrollspy on the nav.

## On your own

This is the last assignment of the semester, and it is meant to go straight
into your final project.

- [ ] **Reveals on one section of your final project.** One section, not all of
      them.
- [ ] **A scrollspy on your nav** if your page has sections.
- [ ] **The reduced motion media query.**
- [ ] **No markers left on.**

Then write one sentence in a comment: **what did you decide not to animate, and
why?** I am marking the restraint as much as the code.

## If it breaks

| What you see | Almost always |
|---|---|
| `ScrollTrigger is not defined` | the plugin script tag is missing or below your code |
| Nothing happens, no error | your selector matches nothing, or the trigger element has no height |
| Everything animates at once on load | your trigger is the wrong element, probably a wrapper that covers the whole page |
| It fires at the wrong moment | turn on `markers: true` and look |
| Content is permanently invisible | a `from` animation that never fired, usually because the trigger never reached its start |
| It works, then breaks after images load | the page got taller after ScrollTrigger measured it. `ScrollTrigger.refresh()` |

Then read the error, then [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).

---

**That is the last new material of the semester.** What remains is your final
project. The docs at [gsap.com/docs](https://gsap.com/docs/v3/) are good, and
you now know enough vocabulary to read them.

New to the repo? Start with [SETUP.md](../../SETUP.md).
