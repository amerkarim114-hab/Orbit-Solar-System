<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Orbit — Solar System Explorer

An interactive map of the solar system that runs entirely in the browser. The planets move at speeds taken from their real orbital periods, so Mercury races around the Sun while Neptune barely shifts. Click any planet to see its data and follow it through the year.

**Built by Amer Karim** with hand-written HTML, CSS and JavaScript. No frameworks, no libraries, no build step.

## What it does

- Canvas renderer with a tilted 3D-style projection, star field, planet shading lit from the Sun, and Saturn's rings.
- Real orbital periods and eccentricities: each planet's angle is computed from the simulated date, so the positions stay consistent over time.
- Time controls: play/pause and a speed slider from a few hours per second up to 200 days per second.
- A running simulation date, so you can watch a year pass or jump through centuries.
- Focus mode: click a planet (or pick one from the list) and the camera follows it, with a data panel for diameter, distance, day length, year length, moons and temperature.
- Pan by dragging, zoom with the scroll wheel, and keyboard support (space to play/pause, arrows to pan, `+` / `-` to zoom, escape to release the focus).
- Responsive layout that turns the data panel into a bottom sheet on phones, and respects `prefers-reduced-motion`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and controls |
| `styles.css` | Theme, layout and responsive rules |
| `app.js` | Planet data, orbital maths, canvas renderer, interaction |

## Running it

Open `index.html` in any modern browser. There is nothing to install.

## Tools used

HTML, CSS, JavaScript (Canvas 2D API).

---

© 2026 Amer Karim
