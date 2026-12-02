# The Bootstrap grid

**Tuesday 8 December, first part.**

[Bootstrap 101](../Boostrap_Gallery/README.md) walks through the grid as prose.
This folder is the same material as a demo page: every behaviour on screen at
once, so you can see what changes when you change a class name.

You only need the stylesheet for any of this. The grid is pure CSS.

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
```

## The sentence this is about

**A row is a flex container, a column is a flex item, and the class names are
the numbers you would have typed yourself.**

You built this by hand in Week 5. Nothing new is happening.

## 1. Container, row, column

```html
<div class="container">
  <div class="row">
    <div class="col">Column 1</div>
    <div class="col">Column 2</div>
    <div class="col">Column 3</div>
  </div>
</div>
```

Three equal columns, and you did not say how wide. Plain `col` means "share
what is left equally", so adding a fourth makes them all narrower on their own.

**`container` versus `container-fluid`:** `container` has a maximum width and
sits centred with space either side. `container-fluid` runs edge to edge. Put
them one above the other on the demo page and the difference is obvious.

## 2. Twelve

Every row is twelve units wide. That is the only number in the system.

```html
<div class="row">
  <div class="col">1</div>
  <div class="col-6">2</div>
  <div class="col">3</div>
</div>
```

`col-6` takes half, and the two plain `col`s split what is left. You can mix
stated widths and automatic ones in the same row.

Go over twelve and the extra wraps onto a new line rather than breaking. Try
it: that is a feature, not a bug, and it is how a long list of cards reflows.

## 3. Breakpoints, which is the actual point

```html
<div class="row">
  <div class="col-6 col-md-4 col-lg-2">...</div>
  <div class="col-6 col-md-4 col-lg-8">...</div>
  <div class="col-12 col-md-4 col-lg-2">...</div>
</div>
```

Read those left to right as **"from this screen size upward"**:

- `col-6` applies at every size, so half width on a phone.
- `col-md-4` takes over at tablet size and up.
- `col-lg-2` takes over at laptop size and up.

The sizes are `sm`, `md`, `lg`, `xl`, `xxl`. No prefix means all sizes.

**This is a media query you did not have to write**, and it is the reason
people reach for the framework. Drag the window narrow and watch the layout
step through the sizes.

## 4. Alignment, which is flexbox wearing a hat

```html
<div class="row align-items-start">
<div class="row align-items-center">
<div class="row align-items-end">
```

The demo page writes the CSS next to each one, so you can see it:
`align-items-center` is `align-items: center`. That is the whole translation.

The same goes for `justify-content-between`, `justify-content-center` and the
rest. If you know the CSS property, you can guess the class name, and when you
cannot, the Bootstrap docs have a table of every one of them.

The demo gives those rows a `min-height` so there is room to see the alignment
happen. Without height, alignment has nothing to do.

## 5. Gutters and offsets

Columns have padding built in, and the row has negative margin to cancel it at
the edges. That is what keeps the gaps even without you counting anything.

`g-0` removes the gutters, `g-5` makes them large. Offsets push a column along
without putting an empty one next to it:

```html
<div class="col-4 offset-4">centred, the long way round</div>
```

## In class

- [ ] Open the demo page and make the window narrow. Watch section 3 step.
- [ ] Change a `col-6` to `col-8` and see what the neighbours do.
- [ ] Add a fourth column to a row of three and then a fifth, until it wraps.
- [ ] Swap `align-items-start` for `align-items-end`.

## On your own

Lay out one page of your final project on the grid.

- [ ] One `container`, with rows and columns instead of your own flexbox.
- [ ] At least one breakpoint, so it is not the same layout on a phone.
- [ ] Then override the colours and fonts so it does not look like Bootstrap.

If your own CSS seems to be ignored, your stylesheet is above Bootstrap's in
the `<head>`, or Bootstrap's selector is more specific than yours. See
[CSS_SPECIFICITY.md](../CSS_SPECIFICITY.md).

---

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
