<p align="center">
  <img src="screenshots/icon.jpg" width="120" alt="Sky Weaver icon: the Sun as a burst of light with planets orbiting it">
</p>

<h1 align="center">Sky Weaver</h1>

<p align="center">
  A live, real-data solar system you can play like an instrument and learn algebra from.<br>
  <b><a href="https://lotusborn19.github.io/sky-weaver/">▶ Open Sky Weaver</a></b> · works offline · installs like an app · free
</p>

<p align="center">
  <img src="screenshots/weave.jpg" width="260" alt="Earth and Venus weaving their 5-petal rose around the Sun">
  <img src="screenshots/earth.jpg" width="260" alt="Earth lit by the real Sun with real coastlines and the real day/night line">
  <img src="screenshots/tones.jpg" width="260" alt="Planet tones panel: each orbit turned into a musical note, with auto-tune">
</p>

## What it is

Sky Weaver draws the solar system **where it really is right now**, and lets you:

- **Watch** pairs of planets weave their resonance patterns. Earth and Venus make a 5-petal rose every 8 years because 8 Earth years ≈ 13 Venus years.
- **Hear** each planet's orbit as a real tone: its year, doubled in speed until you can hear it (Earth's year → **136.10 Hz**).
- **Learn** algebra from the sky in 18 lessons (linear functions to Kepler's equation), each with a live proof from the planets on screen and endless practice problems with worked answers.
- **Travel** to any date and place with the time machine, find planetary alignments, and visit four other real star systems.

Time follows **your real Sun**: it runs forward by day and backward by night (speed = tanh(sun height ÷ 3°)), or switch to ⏱ LIVE to run on the real clock.

## Install it

1. Open **https://lotusborn19.github.io/sky-weaver/** in Chrome or Edge.
2. **Phone:** tap ⋮ → *Install app* (or *Add to home screen* → *Install*).
   **PC:** click the install icon at the right of the address bar.
3. Open it from your home screen or Start menu. It keeps working offline.

## Screenshots

| Earth, real day/night | Live data card | Your sky right now |
|---|---|---|
| <img src="screenshots/earth.jpg" width="240"> | <img src="screenshots/earth-card.jpg" width="240"> | <img src="screenshots/your-sky.jpg" width="240"> |
| **Lessons with live proof** | **Planet tones + auto-tune** | **TRAPPIST-1** |
| <img src="screenshots/lesson.jpg" width="240"> | <img src="screenshots/tones.jpg" width="240"> | <img src="screenshots/trappist-1.jpg" width="240"> |

## Features

- **Real positions:** NASA JPL orbital elements solved with Kepler's equation, accurate to about 1° between 1800 and 2050.
- **Real Earth:** 23.44° tilt, true rotation (IAU), real Sun direction, Natural Earth coastlines, and a dot at your location.
- **Real Saturn:** rings in Saturn's actual equatorial plane, so their tilt toward Earth matches reality.
- **Your sky:** Sun height and direction, sunrise and sunset, sidereal time, Moon phase, your spin speed, nearest planet.
- **Time machine:** any place, any date from year 1 to 9999 (accuracy warning outside 1800–2050).
- **Alignment finder:** seen from the Sun or from Earth (it finds the 2020 and 2040 great conjunctions).
- **Sound:** every planet in sequence, a real-time pulse locked to each orbit, sound of the years, auto-tune to a scale or to a planet's own frequency, and a d-pad.
- **Five systems:** Solar System, TRAPPIST-1, TOI-178, HD 110067, Kepler-90.
- **Learning:** 18 lessons plus Mix, 16 self-checking missions, and a guided tour.
- **App:** installable, works offline, and a wallpaper mode that hides all controls.

## What's real and what's artistic

**Real:** planet positions and distances (as numbers), orbit periods, Earth's tilt, spin and day/night, Saturn's ring tilt, Sun times, Moon phase (mean phase, ±1 day), the tone maths, and every equation.

**Artistic:** surface colours of planets other than Earth (Mars and Jupiter features sit at their real coordinates), exoplanet looks and starting angles, the Milky Way backdrop, and squeezed distances and sizes. Planets are drawn about 2,000× larger than true scale so you can see them.

## Data and credits

- Planet orbits: NASA JPL, *Keplerian Elements for Approximate Positions of the Major Planets*.
- Planet orientation: IAU Working Group on Cartographic Coordinates and Rotational Elements (2015).
- Sun position: NOAA solar calculator formulas.
- Coastlines: [Natural Earth](https://www.naturalearthdata.com/) via [world-atlas](https://github.com/topojson/world-atlas) (ISC licence).
- Exoplanets: Agol et al. 2021 (TRAPPIST-1), Leleu et al. 2021 (TOI-178), Luque et al. 2023 (HD 110067), Shallue & Vanderburg 2018 and the Open Exoplanet Catalogue (Kepler-90).

## How it's built

One HTML file (canvas + Web Audio, no frameworks), plus `manifest.json` and a service worker (`sw.js`) for installing and offline use. No tracking, no ads, no accounts.

## Licence

MIT. See [LICENSE](LICENSE).
