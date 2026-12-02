# ScrollTo: moving the page for people

**Thursday 3 December, first half.**

An anchor link jumps. `href="#contact"` takes you there instantly, and the
jump is disorienting because nothing told your eye which way it travelled.

ScrollToPlugin animates the scroll position instead, so the page travels and
you can see where you went.

## Adding the plugin

GSAP's core is one file. Anything beyond the core is a plugin, which means a
second script tag:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/ScrollToPlugin.min.js"></script>
```

You will also see this line in nearly every GSAP example online:

```js
gsap.registerPlugin(ScrollToPlugin)
```

**Loaded this way, with plain script tags, you do not need it.** The plugin
registers itself as it loads. Our elevator example never calls it, and it
works fine.

Write it anyway, for two real reasons.

**It is required as soon as you use a build tool.** In a Vite or React project
you `import` the plugin, and if nothing in your code mentions it by name the
bundler decides it is unused and throws it away. `registerPlugin` is the
mention that keeps it alive.

**And it fails better.** If the plugin file does not load, a page with
`registerPlugin` stops at once with `ScrollToPlugin is not defined`, which
tells you exactly what is wrong. Without it, GSAP tries to animate a property
it does not recognise and the console fills with hundreds of copies of a much
less useful error, one per frame.

(All of GSAP is free now. There is nothing to buy.)

## The sentence this class is about

**The thing being animated is `window`, and the property is `scrollTo`.**

Once you see that, it is an ordinary tween:

```js
gsap.to(window, 3, {scrollTo: 2140, ease: 'elastic.out'})
```

Three seconds to scroll to 2140 pixels down the page, with an ease. Nothing new
except the target.

---

## The elevator

The example is a building. Five floors stacked down the page, and a column of
buttons on the left numbered 5 to 1, top to bottom, like the panel inside a
lift.

### 1. Hovering a button

```js
navButtons.forEach((button) => {
  button.addEventListener('mouseenter', function () {
    gsap.to(this, {className: 'active', duration: 1})
  })
})
```

`this` inside an ordinary `function` listener is the element that was hovered,
which is why this one is not an arrow function. Arrow functions do not get
their own `this`, and swapping it would quietly break this line. Worth
remembering the next time something `this`-shaped misbehaves.

### 2. Measuring the floors

Each button needs to know where its floor starts. The example measures each
panel at load time and stores the answer on the button with a `data-`
attribute, which you met in Week 10:

```js
floor3Btn.setAttribute(
  'data-scrollpos',
  document.querySelector('#floor3Panel').getClientRects()[0].top
)
```

### 3. Going there

```js
navButtons.forEach((btn) => {
  btn.addEventListener('click', function () {
    const myScrollPos = this.getAttribute('data-scrollpos')
    gsap.to(window, 3, {scrollTo: myScrollPos, ease: 'elastic.out'})
  })
})
```

Read the position back off the button, hand it to GSAP, done.

Three seconds is a long time for a scroll, and `elastic.out` overshoots and
springs back. It is fun here and it would be infuriating on a real site. Try it
at `1` with `'power2.inOut'` and decide which one you would ship.

---

## 4. Breaking it on purpose

The elevator works. Now watch it stop working, without touching the code.

1. Click floor 3. It goes to floor 3.
2. **Scroll down the page by hand, then reload.**
3. Click floor 1.

You land on the wrong floor. Check in the console:

```js
document.querySelector('#floor1Btn').dataset.scrollpos
```

It says 2140, when floor 1 really starts at 4140. Check floor 5 and you get a
negative number.

### Why

```js
document.querySelector('#floor1Panel').getClientRects()[0].top
```

`getClientRects()` and `getBoundingClientRect()` return **viewport**
coordinates. `.top` means "how far below the top of the window is this element
right now", and that answer changes every time you scroll.

`scrollTo` wants a **document** position: how far down the whole page to go.
Those are two different coordinate systems, and this code hands one to
something expecting the other.

Try it. Scroll down 1000 pixels, run that line again, and you get an answer
1000 smaller for an element that has not moved.

### So why has it always worked

The measuring happens inside `DOMContentLoaded`, which fires once, at load,
while the page is at the top. **At scroll position zero the two coordinate
systems give the same number.** The bug has been there the whole time. The one
moment this code runs is the one moment it cannot be wrong.

Reloading while scrolled is enough to ruin that, because the browser puts you
back where you were before your code measures anything.

> A deep link does *not* break it, which is worth knowing because it is the
> obvious guess. Loading `index.html#floor1Panel` still measures correctly,
> because the browser jumps to the fragment **after** `DOMContentLoaded` has
> already run.

## 5. The refactor

Two fixes. The second is the real one.

**The small fix** leaves the structure alone and corrects the arithmetic:

```js
element.getBoundingClientRect().top + window.scrollY
```

Viewport position, plus how far the page is already scrolled, equals document
position. Correct whenever it runs.

**The real fix is to stop storing positions at all.** ScrollToPlugin takes a
selector:

```js
gsap.to(window, {duration: 1, scrollTo: '#floor3Panel'})
```

It works the position out at the moment of the click. Nothing is stored, so
nothing can be stale.

Which means each button only has to know which floor it points at, and you
already know how to do that from the FAQ accordion in Week 10:

```html
<li id="floor3Btn" data-target="#floor3Panel">3</li>
```

```js
navButtons.forEach((btn) => {
  btn.addEventListener('click', function () {
    gsap.to(window, {
      duration: 1,
      scrollTo: this.dataset.target,
      ease: 'power2.inOut',
    })
  })
})
```

**That is the whole thing.** Five `getElementById` lines, five `setAttribute`
blocks and the old click handler all disappear: 53 lines of code down to 27.
It survives the reload test, and it is shorter to read.

If you have a fixed header covering the top of the page:

```js
scrollTo: {y: this.dataset.target, offsetY: 80}
```

### The question to take away

Not "what was the bug" but **"which coordinate system is this number in?"**

Every confusing answer you ever get out of `getBoundingClientRect` is that
question. You now have a story attached to it.

## In class

- [ ] Get one button scrolling.
- [ ] Change the duration and the ease, and pick the pair you would actually
      ship.
- [ ] Break it: scroll, reload, click. Then find the stored number in the
      console and say why it is wrong.
- [ ] Do the refactor with me, and watch half the file go.

## On your own

Put a smooth scroll on your final project's nav.

- [ ] Every nav link scrolls rather than jumps.
- [ ] Use the selector form, not stored numbers.
- [ ] If your header is fixed, use `offsetY` so the heading is not hidden
      underneath it.
- [ ] Under a second, and an ease that does not overshoot. People are trying to
      read, not be entertained.

## If it breaks

| What you see | Almost always |
|---|---|
| Hundreds of `not of type 'ScrollToOptions'` errors | the plugin script tag is missing, so GSAP does not know what `scrollTo` means |
| `ScrollToPlugin is not defined` | the plugin script tag is missing or below your code, and `registerPlugin` caught it for you |
| It scrolls to the wrong place | stored positions measured while the page was not at the top |
| It scrolls somewhere ridiculous | the data attribute came back as a string that is not a number. `console.log` it |
| The heading hides under my header | you want `scrollTo: {y: target, offsetY: 80}` |

---

Next up this class: [ScrollTrigger](../GSAP_ScrollTrigger/README.md), which is
the other way round. Instead of scrolling because of a click, things animate
because of the scroll.

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
