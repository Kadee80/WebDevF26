# Bootstrap components, and utility classes

**Tuesday 8 December, second part.**

The grid is CSS. Components are the parts that **move**, and they need the
second script tag:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
```

Put it at the end of the `<body>`, before your own script.

## The sentence this is about

**You write no JavaScript. You write attributes, and somebody else's
JavaScript reads them.**

## 1. A modal

Two pieces: a button that opens it, and the modal itself sitting in the page
doing nothing until it is asked.

```html
<button
  class="btn btn-primary"
  data-bs-toggle="modal"
  data-bs-target="#wizard"
>
  Open it
</button>

<div class="modal fade" id="wizard" aria-labelledby="wizardLabel" tabindex="-1">
  <div class="modal-dialog modal-dialog-centered">
    <div class="modal-content">
      <div class="modal-header">
        <h1 class="modal-title fs-5" id="wizardLabel">Modal 1</h1>
        <button class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
      </div>
      <div class="modal-body">...</div>
      <div class="modal-footer">...</div>
    </div>
  </div>
</div>
```

Three attributes do all the work:

- **`data-bs-toggle="modal"`** says what kind of thing this button operates.
- **`data-bs-target="#wizard"`** says which one, by id.
- **`data-bs-dismiss="modal"`** closes the one it sits inside.

**Look at what that actually is.** A listener somebody else wrote is reading a
`data-` attribute and toggling a class. You did exactly this in Week 10 with
the FAQ accordion and in Week 11 with the dark mode. The only difference is
that the listener came in the bundle.

So when a modal does not open, debug it the way you would debug yours: is the
id spelled the same in both places, and did the bundle load?

## 2. The wizard

The demo chains three modals: a button inside modal 1 opens modal 2, and a
button inside modal 2 opens modal 3.

That is the same two attributes again, on a button that happens to live inside
another modal. There is no "wizard" feature in Bootstrap. There is just a
button, pointing at the next thing.

Worth sitting with, because it is how most of these components combine. You
are not learning a hundred widgets. You are learning one mechanism.

## 3. Accessibility, which is not optional

The demo carries `aria-labelledby` pointing at the modal's title, `tabindex`
and `aria-label="Close"` on the close button, and Bootstrap manages focus for
you while a modal is open.

Keep those attributes when you copy the markup. They are the difference
between a dialog a screen reader can announce and a trap somebody cannot get
out of. Copying the example and deleting the `aria-` lines because they look
like noise is the most common way people break this.

## 4. Utility classes

```html
<div class="p-3 bg-warning-subtle text-success border border-5 border-danger-subtle rounded-5">
```

That is deliberately ugly, and it is a tour of the naming scheme:

- **`p-3`** padding, on a scale of 0 to 5. `m-3` for margin, `px-3` for
  horizontal only, `mt-3` for top only.
- **`bg-warning-subtle`, `text-success`** the colour names. `primary`,
  `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`, each
  with a `-subtle` variant for backgrounds.
- **`border border-5 border-danger-subtle`** one class turns the border on,
  one sets the width, one the colour.
- **`rounded-5`** corner radius on the same 0 to 5 scale.

Once you see the pattern, you can guess most of them: property, then value,
then optionally a breakpoint. `d-none d-md-block` hides a thing on phones.

**This is the part that is genuinely fast.** It is also the part that makes
every Bootstrap site look the same, so change the colour variables once you
have the layout working.

## In class

- [ ] Get one modal opening.
- [ ] Break it on purpose: misspell the `data-bs-target` id. Nothing happens,
      and nothing appears in the console. Now you know that failure.
- [ ] Chain a second modal to a button inside the first.
- [ ] Change three utility classes on the coloured box and see what each does.

## On your own

- [ ] One component in your final project that you did not write the
      JavaScript for. A modal, a navbar, an accordion, a carousel, your choice.
- [ ] Keep the `aria-` attributes.
- [ ] Restyle it so it is not stock. At minimum the colours and the font.

The [Bootstrap docs](https://getbootstrap.com/docs/5.3/components/) have every
component with copyable markup. That is how everyone uses this, including me.

---

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
