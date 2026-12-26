# Tide Relay · First Crossing

[Watch the full 36-second silent film](FirstCrossing.mp4)  |  [First, middle and last frame of each shot](crossing.jpg)

The wind dislodges a rescue float. Pip, the yellow-scarfed puffin, chases it down. Bay catches the throw and leans across the water. Nori, a fledgling, holds the opposite edge to take a first leap across the inlet.

[![Eight shots of First Crossing](crossing.jpg)](FirstCrossing.mp4)

## Review copy

This is a complete lower-resolution review render of an original short. The earlier four-and-a-half-second study in this repository tests the handoff in isolation.

| Shot | Frames at 24 fps | Action |
| --- | --- | --- |
| S01 | 001–072 | A gust and a call across the water |
| S02 | 073–168 | Tracking the runaway float |
| S03 | 169–288 | A lunge and pickup at frame 206 |
| S04 | 289–384 | Release at 315, apex at 322 and catch at 330 |
| S05 | 385–504 | Carry to the edge |
| S06 | 505–648 | The two-beak grip begins at 596 |
| S07 | 649–768 | Nori takes off at 668 and lands at 698 |
| S08 | 769–864 | Release, set down and reunion |

The digital set, puffins, armatures, prop, materials, cameras and action were built for this production in Blender 5.0.0 with AI-assisted procedural modeling and animation. Cycles rendered the review sequence at 768 × 432. The master project is configured for 1280 × 720 RGB 16-bit PNG, 24 fps, AgX and metric units. No third-party models, textures, music or external video plates.

I reopened a relocated copy with factory settings and automatic scripts disabled. The timeline has eight bound camera markers and three 11-bone armatures. A check of 864 frames confirmed the expected active camera in each. A separate test compared 722 beak anchors with their corresponding points on the rigid rim. Those geometric checks complement the visual review.

To verify the review copy locally with FFprobe, run the following command.

```sh
ffprobe -v error -select_streams v:0 -count_frames -show_entries stream=width,height,r_frame_rate,nb_read_frames,duration -of default=noprint_wrappers=1 FirstCrossing.mp4
```

Expected values are 768 × 432, 24/1 fps, 864 frames and 36.00 s. The SHA-256 of the MP4 is `110d1d82f1691c392ae7aa3418ba3b4da26f71d9d70cac3dda6ef9b78e687eaf`.

SparrowQuay · original animation portfolio. The public review files contain no production source or private client data.
