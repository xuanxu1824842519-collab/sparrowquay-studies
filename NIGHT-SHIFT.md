# SparrowQuay · Night Shift

Two short games about reading the room. One begins on a winter train, the other at the entrance of a moonlit library. Both are original AI-assisted studies with English and Chinese controls.

**How to play** — Choose a ZIP below, select **Download raw file** and extract it. Open a terminal in the directory containing `serve.mjs`. Run `node serve.mjs` with Node.js 20 or later, then open the local address it prints. Stop the server with Ctrl+C before starting the other game. Engine files and notices are bundled. No online assets or account are needed.

## Dusk Archive

[Play Laurel Court · 桂月前庭](MoonCourt.zip) · Three.js r188 · WebGL 2

Guide the fox past the clockwork owls, collect both crystals and reach the turquoise arch. The red tiles show current sight lines. Press F to see what the owls will do next. Arrow keys move, Space waits, V prepares a two-turn veil, Z undoes the last move and R resets the puzzle.

Try walking four squares to the right. The owl spots you on turn four. Rewind one move, then restart. Waiting one beat before walking right changes the patrol timing. The shortest escape takes 24 turns. We finished it with three stars using keyboard input on the extracted build.

![The fox, the owl patrol and the predicted sight lines](mooncourt.png)

## Night Register

[Play First Snow · 初雪信笺](FirstSnow.zip) · Phaser 3.90.0

A train has four compartments and an incomplete manifest. Match each traveller with a piece of luggage and a destination. Click a cell and a card, or use the arrow and number keys. P switches pencil mode. Z and Y undo and redo. The top right control switches language.

Put the compass in compartment one to see a contradiction. Move it to compartment four and the original slot should clear. The finished table has twelve entries and a unique solution among 13,824 complete arrangements. The extracted game was solved in Chromium using its on-screen controls.

![The night train and the four-column manifest](firstsnow.png)

[SHA-256 file list](NIGHT-SHA256.txt) · [More driving, puzzle and motion studies](WORKSHOP.md)

