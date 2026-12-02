# Week 15: Bootstrap, and final presentations

The last week.

## Class notes

- **Tuesday 8 December:** Bootstrap. [The grid](Bootstrap_Grid/README.md),
  then [components](Bootstrap_Components/README.md), and
  [MixItUp](JQ_MixItUp/README.md) if there is time.
  [Bootstrap 101](Boostrap_Gallery/README.md) is the written walkthrough that
  ties them together, and it is the one to read first if you are catching up.
- **Thursday 10 December:** **final project presentations.** Laptops closed.
  Pay attention and respect to your classmates.

Not on the schedule, but here if your project wants it:
[Leaflet and OpenStreetMap](Leaflet_OpenStreetMap/README.md), which picks up
the geolocation work from Week 11 and puts it on an actual map.

Presentation order is generated in class and pasted into [FINAL.md](FINAL.md).

## Why Bootstrap, and why last

Bootstrap is a pile of CSS somebody else wrote. Add one stylesheet and you get
a grid, buttons, modals, navbars and a hundred utility classes, none of which
you have to maintain.

That is worth knowing because a great deal of professional work starts this
way, and because the fastest way to build something presentable is often not
to write the CSS at all.

It comes last on purpose. **You can now read what it is doing.** A row of
columns is flexbox, which you wrote by hand in Week 5. A modal that opens
without you writing any JavaScript is a class being toggled by a listener
somebody else wrote, which is Week 11 with the work already done. If we had
started here you would have learned the class names and not the ideas.

## One warning

Everything in Bootstrap looks like Bootstrap. A site using the defaults is
recognisable across a room, and your final project is marked partly on whether
it looks like yours.

Use the grid, use the components, and then **change the colours, the fonts and
the spacing** until it stops announcing which framework you used. That is what
[CSS_SPECIFICITY.md](CSS_SPECIFICITY.md) is for: your rule and Bootstrap's rule
are fighting, and specificity decides who wins.

## Adding it to a page

Two tags, and nothing to install. The stylesheet goes in the `<head>`:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
```

And the bundle goes at the end of the `<body>`, before your own script:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
```

You only need the second one for the components that move: modals, dropdowns,
carousels, accordions. The grid is pure CSS.

**Put your own stylesheet after Bootstrap's**, or nothing you write will take
effect.

## Homework

[HW.md](HW.md). **Everything is due Friday 18 December.** That is the only
deadline left.

---

New to the repo? Start with [SETUP.md](../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../TROUBLESHOOTING.md).
