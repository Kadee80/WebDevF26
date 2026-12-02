# GSAP: animating with JavaScript

**Tuesday 1 December.** Our first animation library.

Everything you have animated so far has been CSS: a transition on a hover, a
keyframe animation that runs on its own. That works beautifully right up to the
moment you want the animation to depend on something, to happen in a particular
order, or to be told when it has finished. Then CSS runs out, and this is what
people reach for.

GSAP is the animation library most working front end developers use. It is
fifteen years old, it is on an enormous number of commercial sites, and it is
worth two classes of your attention even if you never use it again, because the
ideas in it turn up everywhere.

## Good news about the price

I have told classes in the past that parts of GSAP were behind a paid
membership. **That is no longer true.** GSAP is now completely free, every
plugin included, paid for by Webflow. So there is nothing to buy, nothing to
sign up for, and no reason to pin an old version.

## Adding it to a page

One script tag, at the bottom of your `<body>`, before your own script:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
<script src="js/script.js"></script>
```

Order matters. Your code calls `gsap`, so `gsap` has to exist first. If you see
`gsap is not defined`, your script tag is above the library or you have a typo
in the URL.

## The sentence this class is about

**Tell it what to animate, how long to take, and what the end should look
like.** GSAP works out every frame in between.

---

## 1. A tween

A tween is one animation of one thing. `gsap.to()` means "animate to these
values from wherever it is now".

```js
const sb = document.querySelector('#sb')

gsap.to(sb, 1, {
  x: 800,
  y: -500,
  rotation: 720,
  scale: 0.5,
  delay: 1,
  ease: 'elastic.out',
})
```

Three arguments: **what** to animate, **how many seconds** it should take, and
an **object of what to change**.

Things to notice:

- **`x` and `y`, not `left` and `top`.** GSAP uses transforms, which the
  browser can move around without re-doing layout. It is the smooth option, and
  it is what you want for anything that moves.
- **`rotation: 720`** is two full turns. Degrees, no units needed.
- **`delay`** waits before starting.
- **`ease`** is the shape of the movement: `'elastic.out'` overshoots and
  settles, `'bounce.out'` bounces, `'power2.out'` starts fast and eases off.
  The default is `'power1.out'`, and swapping eases is the cheapest way to make
  something feel different.

There is a visualiser for eases at
[gsap.com/docs/v3/Eases](https://gsap.com/docs/v3/Eases/). Open it, play with
it, and pick one on purpose rather than taking the default.

> **Two ways to write the same thing.** You will see both of these online:
>
> ```js
> gsap.to(sb, 1, {x: 800})              // duration as the second argument
> gsap.to(sb, {duration: 1, x: 800})    // duration inside the object
> ```
>
> They do the same thing. The second is the current style. Our examples use the
> first because that is what they were written in, and both work fine.

## 2. More than one thing at a time

GSAP will take a selector string directly, and animate everything that matches:

```js
gsap.to('.bball', 1, {
  y: 500,
  rotation: 360,
  delay: 3,
  ease: 'bounce.out',
  stagger: {
    each: 0.5,
  },
})
```

No `querySelectorAll`, no loop. And **`stagger`** is the nice part: each
matching element starts half a second after the one before, so five basketballs
drop one after another instead of all at once.

Staggering a list is the single easiest way to make a page feel designed rather
than assembled. Try it on a row of cards.

## 3. Being told when it is over

```js
function imDone() {
  alert("I'm Done!")
}

gsap.to('#sb, .bball', 5, {
  opacity: 0,
  delay: 10,
  onComplete: imDone,
})
```

`onComplete` takes a function, and the no-brackets rule from Week 10 applies:
`onComplete: imDone` passes the function, `onComplete: imDone()` calls it
immediately and passes the answer. Same rule, new place.

Notice that selector: `'#sb, .bball'` is an ordinary CSS selector list, so one
tween can take several different things.

**And notice the `delay: 10`.** That number is a guess at when the earlier
animations will have finished. It is a guess, it is fragile, and the next
section is how to stop guessing.

---

## 4. Timelines

Three tweens with `delay: 1`, `delay: 3` and `delay: 10` is a sequence held
together by arithmetic you have done in your head. Change the middle one's
duration and every number after it is wrong.

A timeline holds tweens in order, and works the timing out for you:

```js
const tl = gsap.timeline()

tl.from('#page-wrap', {opacity: 0, duration: 1})
  .from(hello, 0.5, {left: -1000, opacity: 0})
  .from(awesome, 0.5, {right: -1000, opacity: 0})
  .from(text, 0.5, {bottom: -500, opacity: 0})
```

Each `.from()` starts when the one before it finishes. No delays anywhere. Make
the first one slower and everything after it moves along with it.

**`from` instead of `to`.** `gsap.to()` animates to the values you give it.
`gsap.from()` animates *from* them to wherever the element already is. For
anything entering the screen, `from` is usually what you want: style it where
it should end up, then say where it came in from.

There is also `fromTo()`, which takes two objects when you need to be explicit
about both ends.

### The position parameter

Sometimes you do not want the next thing to wait. An extra argument after the
options object says when to start:

```js
.from(progress, tl.duration(), {scaleX: 0, transformOrigin: 'left'}, 0)
```

That `0` on the end means "start at zero seconds", so the progress bar runs
across the whole timeline underneath everything else. You can also use
`"-=0.5"` to overlap the previous tween by half a second, or `"<"` to start at
the same time as the one before.

`tl.duration()` asks the timeline how long it is so far, which is how that bar
knows how long to take.

> **Old code you will find online.** Our `timeline.html` example uses
> `new TimelineLite()` and `Linear.easeNone`. Those are GSAP **version 2**
> names. They still work, because version 3 keeps them around on purpose, but
> the current way to write them is `gsap.timeline()` and `ease: 'none'`.
>
> This matters because most GSAP answers you find by searching are version 2,
> and now you can tell which is which.

---

## In class

The two files to work from are in `TEACH/` on my screen, and the pieces are all
above. Build them with me:

1. A ball that flies across the page, with an ease you chose on purpose.
2. A row of elements that staggers in.
3. The same sequence twice: once with `delay` numbers, once as a timeline. Then
   change one duration and see which version you have to fix.

## On your own

Put one timeline on your final project page.

- [ ] Three or more things animating in sequence as the page loads.
- [ ] At least one `stagger`.
- [ ] An ease you chose, not the default.
- [ ] No `delay` numbers used to fake a sequence. That is what the timeline is
      for.

Restraint is the assignment. Something that moves once, on purpose, reads as
designed. Everything moving all the time reads as a demo.

## If it breaks

| What you see | Almost always |
|---|---|
| `gsap is not defined` | the library script tag is missing, misspelled, or below your own script |
| Nothing moves, no error | your selector matches nothing. `console.log(document.querySelectorAll('.thing').length)` |
| It animates to the wrong place | `x`/`y` are relative to where the element already is, not to the page |
| It jumps instead of animating | something in your CSS has a `transition` on the same property, and the two are fighting |
| The sequence is in the wrong order | you used `delay` numbers rather than a timeline, and one duration changed |

Then read the error, then [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).

---

Next class: making animations respond to the scroll position.

New to the repo? Start with [SETUP.md](../../SETUP.md).
