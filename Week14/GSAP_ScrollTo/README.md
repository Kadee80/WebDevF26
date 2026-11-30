# ScrollTo: moving the page for people

**Thursday 3 December, first half.**

An anchor link jumps. `href="#contact"` takes you there instantly, and the
jump is disorienting because nothing told your eye which way it travelled.

ScrollToPlugin animates the scroll position instead, so the page travels and
you can see where you went.

## Adding the plugin

GSAP's core is one file. Anything beyond the core is a plugin, which is a
second script tag plus one line of registration:

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.15/dist/ScrollToPlugin.min.js"></script>
```

```js
gsap.registerPlugin(ScrollToPlugin)
```

**Forgetting `registerPlugin` is the number one problem with every GSAP
plugin.** The script loads, no error appears, and the animation simply does
nothing. If a plugin seems to be ignored, check that line first.

(All of this is free now. There is nothing to buy.)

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

## 4. The shortcut the example does not use

All of that measuring is optional. ScrollToPlugin will take a **selector**:

```js
gsap.to(window, {duration: 1, scrollTo: '#floor3Panel'})
```

And if you have a fixed header covering the top of the page, you can hold it
clear:

```js
gsap.to(window, {duration: 1, scrollTo: {y: '#floor3Panel', offsetY: 80}})
```

Both of these work out the position **at the moment you click**, which is the
important difference. The measuring version works out positions **once, at
load**, and then trusts them forever.

### Which leads to today's question

`getClientRects()[0].top` gives a position **relative to the top of the
window**, not to the top of the page. The elevator gets away with it because
that code runs at load, when the page happens to be at the top, so the two
numbers are the same.

Scroll the page down 1000 pixels and measure floor 1 again and you get a
number 1000 smaller. The same element, a different answer.

- [ ] **Try it.** Open the console on the finished example, scroll down a bit,
      and run that same `getClientRects()[0].top` line. Then run
      `document.querySelector('#floor1Panel').getBoundingClientRect().top + window.scrollY`
      and compare.
- [ ] **Then say when the elevator would break**, in a comment. There is a real
      answer and it is not "if you resize the window", because the floors have
      fixed heights.

## In class

- [ ] Get the plugin registered and one button scrolling.
- [ ] Change the duration and the ease, and pick the pair you would actually
      ship.
- [ ] Rewrite one button to use `scrollTo: '#floorNPanel'` and delete its
      measuring code.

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
| Nothing happens, no error | `gsap.registerPlugin(ScrollToPlugin)` is missing |
| `ScrollToPlugin is not defined` | the plugin script tag is missing or below your code |
| It scrolls to the wrong place | stored positions measured while the page was not at the top |
| It scrolls somewhere ridiculous | the data attribute came back as a string that is not a number. `console.log` it |
| The heading hides under my header | you want `scrollTo: {y: target, offsetY: 80}` |

---

Next up this class: [ScrollTrigger](../GSAP_ScrollTrigger/README.md), which is
the other way round. Instead of scrolling because of a click, things animate
because of the scroll.

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
