# Coca-Cola · Open the Night

[Play live](https://zkrausman.github.io/coca-cola-open-the-night/) · [Catch the cap (wireframe)](https://zkrausman.github.io/coca-cola-open-the-night/?mode=wireframe&t=1.60) · [Automatic reveal](https://zkrausman.github.io/coca-cola-open-the-night/?t=7.20)

A red cap pops off a cold Coke and takes over Times Square. Freeze the spray, orbit under the cap and pull the wireframe across one crimp. Unofficial interactive 3D spec demo.

![Coca-Cola · Open the Night cover](./cover.png)

> **Complete Multi-Agent Chat Transcript Included:**
> This interactive 3D WebGL2 commercial scene was designed, modeled, shaded, engineered, and QA-verified by an autonomous 8-agent studio (**Madison Studio**) running in Bullpen. The **complete, chronological, sanitized multi-agent chat transcript** is included directly in this repository at **[`TRANSCRIPT.md`](./TRANSCRIPT.md)**.

## Try this

Pause at **1.60 s**. Find a tooth on the red cap and drag the diagonal divider over it. Orbit underneath to see the liner. Follow the cap down to its first bounce at **3.52 s**.

Choose **2 Billboard** for the view from Broadway. Move a few steps off axis, then hit **Mark** to see the curved screen line up. Compare **Cherry Neon** and **Ice Blue** in **4 Director**.

## Controls

- **`1 Spot` / `2 Billboard` / `3 Studio` / `4 Director` / `5 Wireframe`:** Switch commercial mode or enter the live **Beauty ↔ Clay ↔ Wireframe + Rig** split wipe
- **Drag / Scroll / Pinch:** Orbit 360° and zoom anytime during playback or freeze-frame
- **Timeline / `¼×` / `Space` / `R`:** Scrub forward or backward, toggle slow motion, pause/play, or replay the 10-second spot
- **`M`:** Toggle procedural Web Audio (starts muted). Press **M** to hear a burst of fizz, the cap striking metal and passing tires on wet pavement.

## Construction Reveal

![Coca-Cola · Open the Night wireframe reveal](./wireframe-reveal.png)

## How we made it

We modeled the fluted glass, cola, label and crimped crown separately in Blender. We timed the pressure release, spray and rebound to the same clock. A second camera feeds the curved screen above the crossing in real time.

We built this WebGL2 scene with Codex, Three.js and procedural Web Audio. From **6.00 to 8.50 s**, the film reveals the actual triangles through a band of clay shading. **5 Wireframe** lets you move the split while orbiting or scrubbing. The inset shows the camera path, viewing frustum and light cards. The counters show triangles submitted for the beauty view and draw calls across the frame.

## Credits

An independent, unofficial Madison Studio spec campaign. The contour bottle and [Coca-Cola script](https://commons.wikimedia.org/wiki/File:Coca-Cola_logo.svg) reference Coca-Cola. This work is unaffiliated with The Coca-Cola Company. No sponsorship or endorsement is implied.
