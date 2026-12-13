# Interactive 3D Solar System

An interactive 3D model of the solar system that runs in the browser, built with **three.js (WebGL)**.
I made it for a Computer Graphics course in 2021.

**Live demo:** https://solarsystemobserve.netlify.app/

![Solar system overview](https://user-images.githubusercontent.com/75998991/161551887-f62649de-1921-4ab4-9396-24397b9f5dab.png)
![Planet info tour](https://user-images.githubusercontent.com/75998991/161552270-8a413052-0ea4-49f4-94d2-dda83660b3e7.png)

## Features

- **Sun and eight planets** with texture maps, including Saturn's and Uranus's rings.
- **Rotation and revolution.** Each planet spins on its axis and orbits the Sun. The speeds are scaled from their real relative periods.
- **Orbit paths** drawn as wireframe rings. You can turn them on or off.
- **Planet info tour.** The camera flies to each planet in turn, from Mercury to Neptune, and ends on the Sun. A short description appears for each one: orbital period, distance in AU and a key fact.
- **Free camera.** Use OrbitControls to rotate, zoom and pan around the scene.
- **Space skybox background** and ambient background music.
- **Live controls** in a dat.GUI panel for simulation speed and orbit visibility.

## Controls

| Input | Action |
| --- | --- |
| Left-drag / scroll / right-drag | Rotate / zoom / pan the camera |
| **Planet info** button | Start the guided planet tour |
| **Solar system model** button | Go back to the full solar system view |
| `movespeed` (GUI, 0–5) | Change the simulation speed |
| `ringview` (GUI) | Show or hide the orbit paths |

## Run locally

The page loads ES modules and textures, so you can't open `index.html` straight from the file system. Serve the folder with any static server instead:

```bash
# Python
python -m http.server 8000
# or Node
npx serve .
```

Then open http://localhost:8000.

> three.js r122, OrbitControls and dat.GUI load from the threejsfundamentals.org CDN, so the page needs an internet connection.

## Project structure

```
├── index.html        # Page layout, buttons, info panel styles
├── test.js           # Scene, planets, orbits, animation and tour logic
├── background.jpeg   # Skybox image
├── texture/          # Planet and ring texture maps
├── sound/            # Background music
└── font/             # Typeface JSON (helvetiker)
```

## Tech stack

- JavaScript (ES modules)
- [three.js](https://threejs.org/) r122: WebGL rendering, OrbitControls, AudioLoader
- [dat.GUI](https://github.com/dataarts/dat.gui): runtime parameter controls
- Deployed on Netlify
