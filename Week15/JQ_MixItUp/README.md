# MixItUp: filtering and sorting a gallery

**Tuesday 8 December, if there is time.** Otherwise reference material.

A filterable, sortable grid: click "Dogs" and the cats animate out, click
"Ascending" and the whole thing reorders itself. It is the single most
requested feature in final projects, and it is about fifteen lines.

## Read this part first

This example uses **jQuery 2.2.4 and MixItUp version 2**, and both are old.
MixItUp 3 dropped jQuery entirely and works on plain elements, which is what
you would reach for today.

I am showing you version 2 anyway for two honest reasons. It is what is in
this folder and it works. And **you are going to inherit code like this.**
Plenty of working sites are built on jQuery, and being able to read `$(...)`
without panicking is a real skill. You have met this once already with the
GSAP version 2 syntax in the flying goats demo.

So: recognise it, be able to modify it, and do not start a new project on it.

```html
<script src="https://code.jquery.com/jquery-2.2.4.min.js"></script>
<script src="jquery.mixitup.min.js"></script>
```

Order matters, as always. MixItUp is a jQuery plugin, so jQuery has to exist
first.

## The markup

Three things: a container, the items, and the buttons.

```html
<div class="controls">
  <button class="filter" data-filter=".dogs">Dogs</button>
  <button class="filter" data-filter=".cats">Cats</button>
  <button class="filter" data-filter=".goats">Goats</button>

  <button class="sort" data-sort="myorder:asc">Ascending</button>
  <button class="sort" data-sort="random">Random</button>
</div>

<div id="Container">
  <div class="mix dogs cats" data-myorder="1"></div>
  <div class="mix cats" data-myorder="2"></div>
  <div class="mix dogs goats" data-myorder="3"></div>
</div>
```

- **`class="mix"`** marks an item as something that can be filtered. Every
  item needs it.
- **The other classes are the categories.** An item can be in more than one,
  which is why the first div is both a dog and a cat.
- **`data-filter`** on a button is a CSS selector. `.dogs` shows everything
  with that class, and `all` shows everything.
- **`data-sort`** names a `data-` attribute to sort on, plus a direction.
  `myorder:asc` reads `data-myorder` off each item.

It is `data-` attributes again, exactly like Week 10 and exactly like the
Bootstrap components. You describe what you want in the HTML, and somebody
else's JavaScript reads it.

## Turning it on

```js
$(function () {
  $('#Container').mixItUp({
    load: {
      filter: 'all',
    },
    controls: {
      toggleFilterButtons: true,
      toggleLogic: 'and',
    },
    animation: {
      effects: 'fade scale',
      duration: 500,
      easing: 'ease',
    },
  })
})
```

`$(function () { ... })` is jQuery's "run this once the page is ready". It is
`DOMContentLoaded` in a shorter costume.

The two options worth playing with:

- **`toggleFilterButtons: true`** lets more than one filter be active at once.
  Set it to `false` and the buttons behave like radio buttons instead. Try
  both and decide which your project wants.
- **`toggleLogic: 'and'`** decides what two active filters mean. With `'and'`,
  selecting Dogs and Cats shows only the items that are both. With `'or'`, it
  shows anything that is either. **This is the same decision you made in
  Dynamic Web about combining two filters**, and there is still no universally
  right answer.

## Driving it yourself

The buttons are wired automatically, but you can call it directly:

```js
$('#reset').click(function (event) {
  $('#Container').mixItUp('filter', 'all')
})
```

Useful for a "show everything" link somewhere else on the page.

## In class

- [ ] Get one filter button working.
- [ ] Flip `toggleLogic` between `'and'` and `'or'` and say which you prefer.
- [ ] Flip `toggleFilterButtons` to `false` and watch the buttons change
      behaviour.
- [ ] Change the animation `effects` string.

## On your own

Only if your final project has a gallery that wants filtering. It is not
required, and an unfiltered gallery that looks good beats a filtered one that
does not.

If you do use it:

- [ ] Categories that mean something, not `dogs` and `cats`.
- [ ] A visible active state on the buttons, so people can tell what is on.
- [ ] Something sensible when a filter matches nothing.

The docs are at [kunkalabs.com/mixitup](https://www.kunkalabs.com/mixitup/).

---

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
