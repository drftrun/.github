<p align="center">
  <a href="https://driftengine.dev">
    <img src="https://driftengine.dev/mark.svg" width="76" height="76" alt="" />
  </a>
</p>

<h1 align="center">Drift Technologies</h1>

<p align="center">A 3D engine for the browser, and the games and tools that run on it.</p>

<p align="center">
  <a href="https://driftengine.dev">driftengine.dev</a> ·
  <a href="https://github.com/drftrun/driftengine">source</a> ·
  <a href="https://www.npmjs.com/org/driftengine">npm</a> ·
  <a href="https://script.driftengine.dev">DriftScript</a>
</p>

<p align="center">
  <a href="https://driftengine.dev">
    <img src="https://raw.githubusercontent.com/drftrun/.github/main/profile/images/sponza-night.jpg" width="880" alt="The Sponza atrium at night, lit by braziers and hanging candles, drawn by DriftEngine." />
  </a>
</p>

## DriftEngine

**A 3D engine for the browser, in strict TypeScript, on WebGPU with a WebGL2 fallback.**

The loop, the physics, the audio and the input ship with the renderer, and so do animation,
Gaussian splats, networking and a scripting language for a game's rules. The same build also
installs as a desktop or mobile application, so a product can ship in a tab and in a store without
a second version of it to keep in step.

The simulation advances in fixed steps and the random sequence is frozen across versions, so the
same inputs produce the same session on any machine, this year or next. Shared replays, verified
times and spectating follow from that rather than being fitted afterwards.

<p align="center">
  <img src="https://raw.githubusercontent.com/drftrun/.github/main/profile/images/sponza-noon.jpg" width="436" alt="Noon down the Sponza atrium's nave." />
  <img src="https://raw.githubusercontent.com/drftrun/.github/main/profile/images/showroom.jpg" width="436" alt="A car on a turntable in a lit showroom." />
  <br />
  <img src="https://raw.githubusercontent.com/drftrun/.github/main/profile/images/city-dusk.jpg" width="436" alt="Towers at dusk, every window lit, drawn by the GPU-driven pipeline." />
  <img src="https://raw.githubusercontent.com/drftrun/.github/main/profile/images/storm-sea.jpg" width="436" alt="A lighthouse in a storm at sea, its beam through the rain." />
</p>

It is open source under Apache-2.0 and published to npm. **[driftengine.dev](https://driftengine.dev)**
has the manual, the API reference, every example running in its page and the release history, and
the source is at **[drftrun/driftengine](https://github.com/drftrun/driftengine)**.

## DriftScript

**A strict, hot-reloadable language for behaviour that has to keep running.**

It compiles to JavaScript modules, checks its effects, and keeps state alive across a reload, so a
rule can change while the game runs. DriftEngine games keep their rules in it, and it fits any engine
that ships without a language of its own. **[script.driftengine.dev](https://script.driftengine.dev)**
has the guide and a playground, the source is at
**[drftrun/driftscript](https://github.com/drftrun/driftscript)**, and the
[VS Code extension](https://marketplace.visualstudio.com/items?itemName=DriftTech.driftscript-vscode)
takes its diagnostics, completion and hover from the same compiler.

## Built on it

Three products on one runtime, and no two of them alike.

- **[Driftways](https://play.driftways.app)** · The world is reborn every morning. Run it before
  it's gone. A daily-seeded 3D movement game that lives in the browser, in early access now.
- **[BACKROOMS](https://d4r.io)** · An indoor survival game, lit entirely by what you carry and what
  you find.
- **[Drift Cut](https://driftcut.app)** · Drop in a 3D model and a track. Drift Cut cuts a camera edit
  to the beat and exports it vertical, entirely in your browser.

DriftEngine and DriftScript are our public repositories. The games, Drift Cut, the sites, the design
system they share and the Driftways backend are private.

## Contact

Drift Technologies, Italy · [info@driftengine.dev](mailto:info@driftengine.dev)

[Terms](https://driftways.app/legal/terms) ·
[Privacy](https://driftways.app/legal/privacy) ·
[Cookies](https://driftways.app/legal/cookies)

<sub>The Sponza atrium is from the Intel Sample Library (Frank Meinl and Anton Kaplanyan, 2022), with
the Sponza Addon Package Crew's packs. The other scenes are the engine's own demos.</sub>
