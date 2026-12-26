# SparrowQuay · Depot

A film set on the last platform before midnight, a frame-by-frame study of timing, and four playable studies. The games and viewer run locally. Open a ZIP link, choose **Download raw file** and extract the folder.

## Last Train

[Watch all 30 seconds](LastTrain.mp4) · [Inspect the twelve shots](lasttrain.jpg)

The gate at the end of platform seven is closing. A passenger in a red cap breaks into a run. The officer on duty gives chase. Watch the two leaps at 13.5 and 14.5 seconds. At 19 seconds his left hand reaches her jacket. The next cut keeps both runners in view through the fall.

Blender 5.0.0 · Cycles · 24 fps · 720 frames · silent. The 960 × 540 preview comes from a 1280 × 720 master. The sheet shows the beginning, midpoint and end of every shot.

[![Last Train shot sheet](lasttrain.jpg)](LastTrain.mp4)

## Third Boat

[Download the 181-frame viewer](ThirdBoat.zip) · Self-contained HTML and H.264

Open `index.html` with Chrome or Edge and jump to F135. The third boat arrives in the centre while the landing stage is still on the right. Step forward one frame. The stage has moved left, a beat too late. For a contrasting example, inspect the shift and catch on F90.

This is actual gameplay from an original three-lane game. An automated player used keyboard input. Four simulation ticks elapse per video frame. The clock, input edges and events are available beside the picture, including frames without a keypress.

[![Third Boat frame viewer](thirdboat.png)](ThirdBoat.zip)

## Maple Letter

[Download the postal route](MapleLetter.zip) · Phaser 3.90.0

Run `node serve.mjs` in the extracted folder with Node.js 20 or later and open the local address it prints. Click the maple workshop to walk there, press E to deliver and Enter to fold the letter. For a three-star return, collect both stamps and light the western campfire before heading back to the post office.

[![The village post office](mapleletter.png)](MapleLetter.zip)

## Gear Scramble

[Download a single 16-beat event](GearScramble.zip) · Three.js r188 · WebGL 2

Start the local server as above. Press Enter, then choose a direction each beat with WASD. Add Space for a two-tile dash. Silver gears score two and gold gears score four. A second player can join from the lobby using the arrow keys and Enter. Rewind the result to see how collisions change the leader.

[![Robots during the fifth beat of Gear Scramble](gearscramble.png)](GearScramble.zip)

## Moonlit Overture

[Download the opening act](MoonlitOverture.zip) · Phaser 3.90.0

Start the local server as above. Press Enter to race a rival across a theatre. Jump with Space and hold the down arrow to slide. Hold X to grab the moving ring, then release inside the green arc. The route covers 520 metres and passes six golden tickets.

[![An aerial swing through the theatre](moonlitoverture.png)](MoonlitOverture.zip)

## West Mirror

[Download the survey](WestMirror.zip) · PlayCanvas 2.25.0 · WebGL 2

Start the local server as above. Click station A to steer around the rock spires. Tap R twice and E to align the first mirror. Scan with X, return to base and send the chart with E. Finding both relics and visiting two outposts without a tow earns all three stars.

[![A rover scanning at the ochre arch](westmirror.png)](WestMirror.zip)

Original AI-assisted studies by SparrowQuay. Third-party runtimes keep their own notices in the respective packages.

## File integrity

SHA-256 of the media and playable archives in this edition.

```text
87d1cb055b49a071f59b6c4f8921d8c7ee1dce55f0d340d950a0e62d04506c1f  LastTrain.mp4
64dad8f43f0fdc7475092d15f23e1ba89dbeb58ea0affa56c76313dd43020131  lasttrain.jpg
cd17b20838f4beac670641a3179c85bc0f5d0d3b237fcdee4525f1f98a8b9c42  ThirdBoat.zip
3fc60f9872fb3a01df9ed68cb208c2e093dac577a791c380b15058ccf425a28d  thirdboat.png
c46586f9d3da63a62317946667ad940a441177cdcee9563e89b4c4a3423f70b1  MapleLetter.zip
73f12bf1af0a45af9bff24f80e2bbd0c3b57b12a655668098ec522cd3525cded  mapleletter.png
789e407cfcca0559616325f9fd0e50332269b4ca802c41e8a23ed30e2b8b63e8  GearScramble.zip
bebd50c638929b497c7fe072b0b99fae015550adba26ec62e1a4b0f0e25318b1  gearscramble.png
3fe032817d728953befba94d0ecc68ede4687292e892400e3aaad9effacd37fd  MoonlitOverture.zip
d1d3215332394f76187c6d2e607ddf30fcb71a439de6e2bf1e7f0a7d8d3a75e9  moonlitoverture.png
5958e3add10c541d10ff2a0ddda6e26b5339d625fd870f81898ef27f65a14cbc  WestMirror.zip
33178edf2b02ba1d78f36e486555d8919c9ec7e71436bf316cd469933046d659  westmirror.png
```
