# SparrowQuay · Alpine

Two short films about the way materials move, followed by four playable experiments in timing. The clips are silent, at 24 fps. Each sheet shows the first, middle and last frames of every shot. Choose **Download raw file** if the browser does not play a clip inline.

## White Gorge

[Watch the avalanche](Gorge.mp4) · [Six shots](gorge.jpg) · [Compare the two simulations](shunt.jpg)

A slab fractures and tumbles down a narrow gorge. Watch the spray above the rock as the dense snow leaves. At frame 340 the rock's vicinity still holds 28% of the peak airborne amount, while less than 2% of the peak heavy snow remains there.

I translated the rock 3.75 metres across the channel, then recomputed the surface flow and the powder. The two images below use the same lens, frame, slope, initial conditions and random seed. The bars show how much snow has reached either side downstream. The graph follows a 12-metre stretch centred on the rock.

[![Two runs and measurements of the powder cloud](shunt.jpg)](shunt.jpg)

Blender 5.0.0 · Cycles · 480 frames · 20 seconds · 960 × 540 preview from a 1280 × 720 master. Particle-to-grid surface flow with airborne fines and a cylindrical contact proxy. This is a visual effects model.

## First Drop

[Watch the extraction](FirstDrop.mp4) · [Eight shots](firstdrop.jpg)

Follow a fresh dose from tamping to the last drop. The two initial beads separate on frames 436 and 451. A continuous thread of coffee follows, breaking into two last drops. Frame 755 marks the final arrival at the cup.

[![Eight views of an unbranded espresso machine](firstdrop.jpg)](FirstDrop.mp4)

Blender 5.0.0 · Cycles · 864 frames · 36 seconds · 960 × 540 preview from a 1280 × 720 master. An animated mechanical rig and a baked geometry model of the liquid share a single time base.

## Playing the short editions

Extract one ZIP, enter the extracted folder and run `node serve.mjs` with Node.js 20 or newer. Open the local address it prints in a modern browser with WebGL 2. No sign-in or dependency download is needed to play. Each archive includes the runtime, notices and controls.

## Icing Line

[Download the factory](IcingLine.zip) · PlayCanvas 2.25.0

Press Enter, walk with A and D, and use Space to dress up as a parcel. Blue gates admit parcels. Orange gates admit couriers. F distracts a guard once per floor. Use E to collect the tins and ride the lift. Try to escape with three badges without raising the alarm.

[![A three-storey conveyor maze](icingline.png)](IcingLine.zip)

## Sail Reef

[Download the two berths](SailReef.zip) · PlayCanvas 2.25.0

Change the lift on the two balloons and slide cargo between bays. Both ends must settle in their sockets. Try P, B, 5, then Space at the first stop. Carry the same load forward to the second.

[![Balance a floating post boat](sailreef.png)](SailReef.zip)

## Twin Ferns

[Download the first cabinet](TwinFerns.zip) · Phaser 3.90.0

Set the angles and spring strengths before launching the ball. Try Right, F, 2, Left, Left and Space. The ball hits the first plate once and the second twice, lighting three buds before finding the flower.

[![Brass springs and a flowering clock](twinferns.png)](TwinFerns.zip)

## Lyra Run

[Download the first race](LyraRun.zip) · Three.js 0.188.0

Start with Enter. Use A and D to change the direction of gravity in a six-sided tunnel, Space to jump and S to dive. Turn right at the first gate to collect the first seal. Turn left for a safer route.

[![Gravity race inside a hexagonal track](lyrarun.png)](LyraRun.zip)

Original AI-assisted work by SparrowQuay. Third-party tools and runtimes retain their respective licenses.

## File integrity

SHA-256 digests for the films, stills and playable archives in this edition.

```text
97a3d5ff04118a076c34f1554d2164202b232a4db59541545ac25bfa4cd93125  FirstDrop.mp4
bfb162b0d8df7bdf3c4e7234fd30f3cd1e0b2f10b4aa96c4e7a4299bf26c98c3  firstdrop.jpg
58f17495e59290ef79b054a01e550f493be03c0714b4e71c79c39aa3abb99bf9  Gorge.mp4
cad8116cd28ad838dd7787955263cf0041b7227acdb60094cc37ebfeb68c4688  gorge.jpg
43c902b576f2ebf775be7cac4e4041df420d5ab29949449d02ab0d9b1035309a  shunt.jpg
a1a855d680095beba70165b8a2677c4afc76db9696a989dab599042d1f7c5eac  IcingLine.zip
2ba076f2e3899ab1734fbb06a7ad662ecc7b0270e241cfa4d5fa8891f3e0fbe1  icingline.png
997d3499e1a7865197bb95dc2b8c86f5e4fc7a6033c2540e2c0f2384d99b9ff6  SailReef.zip
f4b28542b3a950d795b4f6c0c67a926c7fe48f66c55434c9b529f2a54562e06e  sailreef.png
95f3980d37e14c969025578bf820dfbc6ceb386e5c6bf28ecaee8f91dbff92b1  TwinFerns.zip
7d43b8dfceb3b87fc7c3f72873492ac7a5a92545c1d3de3b3819ba1fb0794873  twinferns.png
04cbe5ae288a1ccace73a3d237c33ae0dbad0c813cfe863143fe387a216c4ce3  LyraRun.zip
e29db3bca84628f5159979b7631525cc93eaac5e5b0a5883d8e6c305610f1a51  lyrarun.png
```
