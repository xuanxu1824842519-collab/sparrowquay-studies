# SparrowQuay · Play & motion studies

Five stand-alone games, one Godot playthrough, and three silent Blender shorts. These are original AI-assisted studies. Render and input checks below were measured on the files in this revision.

| Playable study | Engine | A quick challenge |
| --- | --- | --- |
| [Ridge Vector · First Pass](FirstPass.zip) | Three.js r188 | Beat four rivals to the gate at 620 m. |
| [Pocket Pier · One-lap dash](ToyHarbor.zip) | PlayCanvas 2.25 | Hit four ramps in one lap. |
| [Buoyline · Beacon Bay](BeaconBay.zip) | Phaser 3.90 | Dock both ferries in eight beats. |
| [Cinder Relay · Firelight Ridge](FireRidge.zip) | Phaser 3.90 | Collect all three sparks and reach the door. |
| [Salt Run · Rust Basin](RustBasin.zip) | Phaser 3.90 | Race two clean laps and save a ghost. |

Choose a ZIP, use **Download raw file**, and extract it. In the folder containing `serve.mjs`, run `node serve.mjs` with Node.js 20 or later. Open the loopback address printed in that terminal. Stop the server with Ctrl+C before launching the next study. All runtime libraries are included with their notices. The first two games need a WebGL 2 browser. No login, build, external services or online assets are required during play.

## Ridge Vector

[Play the 620 m sprint](FirstPass.zip) · One frozen crossing, five cars. Hold ↑ to launch, tuck behind a rival to store energy, then press X with the throttle. The blue ice near 332 m reduces grip. Our keyboard run reached the gate in 793 simulation steps and finished first. It detected the slipstream, ice, boost, two contacts and zero barrier hits.

![A bend among snow-covered trees](firstpass.png)

## Pocket Pier

[Play one lap](ToyHarbor.zip) · The red kart starts third. Hold ↑, use ← for the inside and → for the outside. Aim at the orange ramps and avoid the purple spills. The Windows keyboard run finished first in 453 steps, with all four ramps, no oil or rail contacts and three stars.

![A red kart races through the lighthouse circuit](toyharbor.png)

## Buoyline

[Play Beacon Bay](BeaconBay.zip) · Turn individual channel pieces, pick a delay and launch both ferries. Follow the two striped docks. The validation route got both boats home on beat eight.

![Two ferries at the tidal islands](beacon-bay.png)

## Cinder Relay

[Play Firelight Ridge](FireRidge.zip) · A/D to run, Space to jump, X to dash and switch bridges. Our input check reached the door with three sparks, two bridge changes and no deaths.

![Firelight at the first causeway](fireridge.png)

## Salt Run

[Race at Rust Basin](RustBasin.zip) · Use ↑ to accelerate, Space while steering to build boost, X to spend it. R recovers the car at a cost of two seconds. A complete run cleared 20 gates in sequence and finished first in 1,943 steps.

![Rust Basin from above](rustbasin.png)

## Meridian

[Watch three chapters](windtower-demo.mp4) · [Still](windtower-demo.png) · Godot 4.5.1, 752 frames at 30 fps. Record one trip to the blue bell and play it back while taking a second route to the amber bell. The six-chapter reference build was checked through its main scene using 322 key transitions.

![Two bell routes against a sunset](windtower-demo.png)

## Bay Four

[Watch the film](BayFour.mp4) · [Twelve-shot contact sheet](bayfour.jpg) · Blender 5.0.0, Cycles, 30 seconds, 24 fps. A worker catches sight of a loose hoist pin. Watch the glove contact on frames 332–364 and the crate land on frame 446. Both rigs, their wardrobe and the gantry are original.

## Sundog

[Watch the film](Sundog.mp4) · [Twelve-shot contact sheet](sundog.jpg) · Blender 5.0.0, Cycles, 30 seconds, 24 fps. A young pilot evades a rail patrol inside an abandoned mill. The aircraft clears a closing shutter around frame 420 and banks into a vent at frame 557. Independent checks compare both thumb controls across all 720 frames and sample the moving openings using the transformed bounds of 109 aircraft meshes.

## Twin Tide

[Watch the mechanism](TwinTide.mp4) · [Five moments](twintide.jpg) · Blender 5.0.0, Bullet and Cycles, 13 seconds, 30 fps. Only the first domino is keyed. The splitter launches two 74-tile trains. Both hinged flags move their dial needles. Removing N-19 in a fresh simulation leaves the upper flag at rest while the lower flag still tips. We measured 160 bodies crossing 42° in the intact simulation, 103 after removing one tile.

## File integrity

The SHA-256 values in [WORKSHOP-SHA256.txt](WORKSHOP-SHA256.txt) refer to the downloadable files in this revision. Each playable ZIP includes its own source and license notes. Timing and finish positions can vary across devices. The Windows sample checks used Chromium 159 with scripted keyboard or pointer input.

