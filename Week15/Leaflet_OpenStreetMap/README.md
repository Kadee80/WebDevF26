# Leaflet: putting your location on a map

**Reference material.** Not on the Week 15 schedule, and worth an hour if your
final project has anything to do with place.

In Week 11 you asked the browser where the user was and printed two numbers.
Nobody can read two numbers. This puts them on a map, and it is about twenty
lines.

## What you are using

**Leaflet** is a mapping library: it draws the map, handles the dragging and
zooming, and puts markers on it. **OpenStreetMap** is where the map pictures
come from. They are separate things, and that separation is the first idea.

Both are free, and neither needs an account or a key. That is unusual and it
is why this is the one I teach.

```html
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
```

```html
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```

**The stylesheet is not optional.** Leave it out and you get a pile of
misplaced tiles instead of a map, with no error to explain it. That is the
single most common way this goes wrong.

## The div needs a height

```css
#map {
  height: 450px;
  width: 100%;
  max-width: 800px;
}
```

```html
<div id="map"></div>
```

An empty div is zero pixels tall, and a map in a zero pixel box is invisible.
**If your map does not appear, check this before anything else.** It is the
second most common way this goes wrong, and like the first it produces no
error at all.

## 1. Where are they

Straight out of Week 11:

```js
if (!('geolocation' in navigator)) {
  status.textContent = 'Geolocation is not supported in your browser.'
} else {
  navigator.geolocation.getCurrentPosition(showOnMap, handleError)
}
```

`getCurrentPosition` takes **two functions**: one for when it works, one for
when it does not. No brackets on either, same rule as every listener since
Week 10.

Note `'geolocation' in navigator`. That is asking whether a key exists on an
object, which is Week 12, used for a real purpose.

## 2. Unpacking the answer

```js
const showOnMap = (position) => {
  const {latitude, longitude, accuracy} = position.coords
```

That second line is **destructuring**, and it is new. It is shorthand for:

```js
const latitude = position.coords.latitude
const longitude = position.coords.longitude
const accuracy = position.coords.accuracy
```

Three names, pulled out of an object in one line, each matching a key. You
will see this constantly in modern JavaScript and now you know what it is.

`accuracy` is a radius in metres. It is honest about how sure the browser is,
and on a laptop with no GPS it can be hundreds of metres.

## 3. The map

```js
const map = L.map('map').setView([latitude, longitude], 16)

L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  attribution: '&copy; OpenStreetMap contributors',
  maxZoom: 19,
}).addTo(map)
```

**`L` is Leaflet's one global.** Everything hangs off it.

`setView` takes the centre as `[latitude, longitude]` **in that order**, and a
zoom level. 1 is the whole planet, 16 is a neighbourhood, 19 is as close as
OpenStreetMap goes.

Then the tiles. Look at that URL: `{z}/{x}/{y}.png`. The map is thousands of
little square images, and Leaflet works out which ones your screen needs and
fetches those. Drag the map with the network tab open and watch them arrive.

**`attribution` is a requirement, not decoration.** OpenStreetMap is made by
volunteers and the credit is the condition of using the tiles for free. Spell
it `attribute` by mistake and the credit silently never appears, which is both
a bug and bad manners.

## 4. Things on the map

```js
L.circle([latitude, longitude], {
  radius: accuracy,
  color: '#3b82f6',
  fillColor: '#93c5fd',
  fillOpacity: 0.2,
}).addTo(map)

L.marker([latitude, longitude])
  .addTo(map)
  .bindPopup(`<strong>You are here</strong><br/>Lat: ${latitude.toFixed(5)}`)
  .openPopup()
```

A circle drawn at the accuracy radius, so the uncertainty is visible rather
than hidden. Then a pin with a popup.

Note the chaining: `.addTo(map).bindPopup(...).openPopup()`. Each one hands
back the thing it was called on, so you can keep going. `.toFixed(5)` cuts
fifteen decimal places down to something a person can read.

## 5. The part worth your attention

```js
const handleError = (error) => { }
```

An empty error handler is the whole lesson. **Say no to the permission prompt
and a page with that handler sits on "Finding your location..." forever**, with
no map and nothing in the console. It looks broken when all that happened is
that somebody exercised a choice you gave them.

The error object tells you which of three things happened:

```js
if (error.code === error.PERMISSION_DENIED) {
  status.textContent = 'You said no, which is fine. Nothing else here needs it.'
} else if (error.code === error.POSITION_UNAVAILABLE) {
  status.textContent = 'Your browser could not work out where you are.'
} else if (error.code === error.TIMEOUT) {
  status.textContent = 'That took too long. Reload to try again.'
}
```

**Test the refusal path.** In Chrome, click the icon at the left of the
address bar, set Location to Block, and reload. Your page should say something
sensible. Most people never try this, and most pages fail it.

This is the same point as the API lesson in Week 13: a thing that can fail
will fail, and silence is the worst way to handle it.

## On your own

Only if your project wants a map.

- [ ] A map centred somewhere that matters to your project, not just the user.
- [ ] At least one marker with a popup you wrote.
- [ ] A working refusal path. Block location in your browser and look at it.
- [ ] The attribution, spelled correctly.

To place several things, put them in an array of objects and loop, which is
Week 12 again:

```js
const places = [
  {name: '370 Jay St', lat: 40.6947, lon: -73.9866},
  {name: 'ITP', lat: 40.7294, lon: -73.9940},
]

for (let i = 0; i < places.length; i++) {
  L.marker([places[i].lat, places[i].lon])
    .addTo(map)
    .bindPopup(places[i].name)
}
```

You do not need geolocation at all for that version, which makes it easier to
build and easier to demo.

## If it breaks

| What you see | Almost always |
|---|---|
| No map, no error | the `#map` div has no height |
| Tiles scattered and overlapping | the Leaflet stylesheet is missing |
| `L is not defined` | the Leaflet script is missing, or below your code |
| Map is grey, console shows failed tile requests | you are offline, or the tile URL has a typo |
| Stuck on "Finding your location" | you denied permission and the error handler is empty |
| Marker in the wrong hemisphere | longitude and latitude the wrong way round |

Leaflet's own [quick start guide](https://leafletjs.com/examples/quick-start.html)
is short and good.

---

New to the repo? Start with [SETUP.md](../../SETUP.md). Stuck on something? [TROUBLESHOOTING.md](../../TROUBLESHOOTING.md).
