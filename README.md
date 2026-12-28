# AE Logo 3D

My logo as a brushed steel object in the browser, with two 3D games about security.

**Open it: [asem-ebrahim.github.io/ae-logo-3d](https://asem-ebrahim.github.io/ae-logo-3d/)**

This repository holds the built site. The JavaScript is minified.

## What happens on the page

- **Opening:** five metal pieces fly in and lock together around a blue light
- **Click the logo:** it breaks apart and reassembles
- **Drag:** it turns, then springs back
- **Scroll:** the pieces lock into place one after another
- **Launch an attack:** red bolts hit the logo, which flashes and recovers

## Firewall

Requests fly at your server. Read each one, destroy the attacks and let real visitors through. Six waves cover SQL injection, cross-site scripting, path traversal, command injection, server-side request forgery and a final mix. Some safe requests look suspicious on purpose, such as `name=O'Brien`.

Play with a mouse, a touch screen, or the arrow keys and Space.

The attacks are textbook strings drawn on screen. The game never sends them anywhere.

## Vault

A small program checks the dials on a vault door. Read its assembly code, work out which digits it accepts, then run it and watch each line execute. There are five locks, and the numbers change every time. Tests confirm that each lock has exactly one answer.

## How it works

The shape comes from one small set of 2D coordinates, extruded into 3D with Three.js. The metal reflects a hidden room of light panels, so no image files are used for lighting. The floor is a mirrored second render that blurs with distance. Bloom, vignette and film grain are custom shader passes. GSAP drives the movement.

## Performance and accessibility

- Resolution drops first on slow devices, then the extra effects turn off
- Rendering stops while the tab is hidden
- Visitors who ask for reduced motion get a still scene
- Without WebGL, the page shows the flat logo and all the text

## Privacy

The site has no tracking, no cookies and no forms. Best scores and the sound setting stay in your browser. The font and scripts are served with the page, so it makes no third-party requests.

## Built with

[Three.js](https://threejs.org) (MIT), [GSAP](https://gsap.com) (standard license) and [Archivo](https://github.com/Omnibus-Type/Archivo) (OFL).
