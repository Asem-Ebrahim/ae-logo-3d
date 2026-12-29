# AE Logo 3D

I turned my logo into a piece of brushed steel you can throw around in the browser. Then I added two 3D games about security.

**Open it: [asem-ebrahim.github.io/ae-logo-3d](https://asem-ebrahim.github.io/ae-logo-3d/)**

This repo only has the built site, so the JavaScript is minified.

## What happens on the page

- **Opening:** five metal pieces fly in and lock together around a blue light
- **Click the logo:** it breaks apart and reassembles
- **Drag:** it turns, then springs back
- **Scroll:** the pieces lock into place one after another
- **Launch an attack:** red bolts hit the logo, which flashes and recovers

## Firewall

Requests fly at your server. You read each one, shoot the attacks and let real visitors through. There are six waves: SQL injection, cross-site scripting, path traversal, command injection, server-side request forgery, then a mix of everything. I made some safe requests look bad on purpose, like `name=O'Brien`.

You can play with a mouse, a touch screen, or the arrow keys and Space.

The attacks are textbook strings drawn on the screen. Nothing gets sent anywhere.

## Vault

A small program checks the dials on a vault door. You read its assembly, work out which digits it wants, then run it and watch it go line by line. There are five locks and the numbers change every time. Each lock has exactly one answer, and I have tests that check that.

## How it works

The whole shape is one small set of 2D coordinates that I extrude into 3D with Three.js. The metal is reflecting a hidden room full of light panels, so there are no image files for the lighting. The floor is the scene rendered a second time, mirrored, and it gets blurrier with distance. Bloom, vignette and film grain are my own shader passes, and GSAP does the movement.

## Performance and accessibility

- Resolution drops first on slow devices, then the extra effects turn off
- Rendering stops while the tab is hidden
- Visitors who ask for reduced motion get a still scene
- Without WebGL, the page shows the flat logo and all the text

## Privacy

There's no tracking, no cookies and no forms. Your best scores and the sound setting stay in your browser. The font and scripts come with the page, so nothing is loaded from other sites.

## Built with

[Three.js](https://threejs.org) (MIT), [GSAP](https://gsap.com) (standard license) and [Archivo](https://github.com/Omnibus-Type/Archivo) (OFL).
