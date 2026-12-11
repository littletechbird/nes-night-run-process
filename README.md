# Neo Tokyo: NES Night Run (Viznut Chase)

A pixel chase through a neon city at night, drawn pixel by pixel in code from the song itself. Nothing is AI-filmed.

An original ByteBeat instrumental and a coded 8-bit video by littletechbird, starring helmeted **Littletechbird**.

Part of the **Neo Tokyo set**: ten videos for one album, made by littletechbird. This page stands on its own; the other videos are linked at the bottom.

## Watch

| What | Link |
|---|---|
| The video (4K) | https://www.youtube.com/watch?v=GNGxv-_N1Xk |
| X post | https://x.com/littletechbird/status/2117817734696431991 |
| X post (album announcement) | https://x.com/littletechbird/status/2117997304150200700 |
| ByteBeat editor credit | @vvolhejn (named in the X post: "Made with ByteBeat editor by @vvolhejn") |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for Neo Tokyo: NES Night Run (Viznut Chase)](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*

![Neo Tokyo NES Night Run, a frame from the drop-1 run, 4K master](images/frame-drop1-run.jpg)

![Neo Tokyo NES Night Run, a frame from the double-time drop 2, 4K master](images/frame-drop2-run.jpg)

*Two frames from the finished 4K master, chosen for sharpness away from flash frames (about 0:36 in drop 1 and 1:18 just after the drop-2 landing).*

## What shipped

| Item | Value |
|---|---|
| Song | *Viznut Chase v2* (album title *NES Night Run*), a coded ByteBeat instrumental, not Suno. 150 BPM, 4/4, E minor, 2:14.4, 84 bars. Drop 1 is half-time, drop 2 is double-time two-step |
| Format | Native 4K from code (a fresh native render, never an AI upscale). The paper plan's review canvas was 320×180 logical pixels scaled 6× nearest-neighbour to 1920×1080 at 24 fps; 4K is the same pixels at 12× |
| Picture | Side-scrolling night run: each arp note is a tower whose height is its pitch, towers light as they reach the runner, passed towers stay magenta, coming ones are blue |
| Posted | 2026-11-03 on YouTube (2:14) |
| Palette | Real NES 2C02 colours only, mostly black, one small set per zone: night navy, neon magenta, cyan, a red moon, warm window yellow |

## Honesty note

This write-up uses only what the video's own YouTube description, the author's X posts and the surviving paper plans and logs say. The per-shot logs for most of this album were cleaned up after delivery, so anything not stated is left out rather than guessed.

## What ByteBeat is

A ByteBeat song is a tiny formula of a time counter `t`, evaluated thousands of times a second; the low 8 bits of the result are the audio sample. Three classics used while learning the form:

```
viznut classic   t*(t>>5|t>>8)>>(t>>16)
sierpinski       t&t>>8
42 melody        t*(42&t>>10)
```

Because the music *is* math, the picture can be driven by the same math.

## The story and the tone

**Tone rule: it should feel like a late night with an NES, not a parody of one.** Littletechbird runs rooftops across a cold neon city; the level *is* the score. The X post says it comes from "late nights playing Strider in my bedroom as a kid", and the style notes took only the spirit of that game (black-heavy palettes, a small acrobatic hero with a bright accent, wordless HUD). No Capcom names, sprites, tiles, enemies or layouts were used, and every pixel is drawn by the project's own code.

## Method rules

- **Draw it, don't generate it.** No generated art pixelated and passed off as coded; every pixel comes from code.
- **The song clock owns the cut.** Moves land on times from the track's event map (every kick, snare, hat, note, bar and section, at 24 fps), never on an even split. Each frame is a pure function of song time, so any flaw can be re-rendered on its own.
- **Music to picture:** arp notes are towers, kicks shake the screen one pixel in the drops, snares flip the neon signs, the riser lifts raster bars up the sky, the reese hum wobbles the far skyline, the sub sets the moon's size.
- **Motion law:** no stills, no Ken Burns, no freeze holds; the end card is the only hold. One flash frame, on drop landings only.
- **No on-screen text,** and the audio master is muxed untouched.

## Pipeline

| Step | Tool |
|---|---|
| Song | ByteBeat formulas in Python; the lead arp is the viznut formula over E natural minor |
| Event map | Python analysis of the track at 24 fps (hits, notes, bars, sections, drops) |
| Picture | Python with numpy and PIL, nearest-neighbour scaling |
| Mux, QA | ffmpeg; separate sync, arp, motion and overlap check scripts |

## How it was made

### Paper first

A paper plan offered three looks for the four ByteBeat tracks (neon line-art city, NES pixel run, oscilloscope) and recommended piloting the NES run on this track, because it was the furthest from the earlier anime reels and the engine could be proven for free.

### The proof

A 9.6 s proof covered the end of the second build into the first bars of drop 2 (1:13.6 to 1:23.2): the runner takes off at 1:15.6, does a tucked somersault over a gap, and lands exactly on the drop at 1:16.8, where the dark pixels flash magenta for one frame and the scroll speed doubles. It rendered 230 frames in about five seconds.

### Full build

Four review versions (v1 to v4) were built section by section, each with contact-sheet LOOKs, then a native 4K final from the v6 script, with sync, arp, motion and overlap checks run against the event map.

## What broke and how it was fixed

| Problem | Fix |
|---|---|
| Proof v1: the sprite was a tiny blob and the bottom third of the frame was empty | v2: runner about 46 px tall with a readable run cycle; the note light moved just ahead of his visor so his body doesn't hide it |
| Proof v2: the foreground was empty | v3: windows that change on the kicks and neon sign blades that flip on the snares |
| Proof v3: a stiff mid-air pose for 1.2 s | v4: a tucked somersault in 45-degree steps, so it stays pixel-crisp |

Honest flaws the plan listed for the proof: the sprite is simple, the pure NES blue is loud, tall octave-up towers cover much of the moon, and it follows the NES palette but not NES hardware rules (no tile grid, no sprites-per-line limit, a 16:9 canvas).

## Numbers

Track 2:14.4, 84 bars, 150 BPM. Cost to render: nothing but electricity, no paid generation.

## Lessons learned

1. **When the music is math, draw the math.** Coded visuals are frame-exact because they are computed from the same time axis as the sound.
2. **Prove the engine on 10 seconds first.** The four proof versions fixed the sprite, foreground and pose before any full render.
3. **Make the hard moment the proof.** The somersault landing on the drop was the riskiest moment, so it was the one the proof tested.
4. **Borrow a mood, not a game.** The style notes list what is taken in spirit and what is explicitly not taken.
5. **Never AI-upscale coded frames.** Render natively at the target size.


## Credits

- **Music, characters and creative lead:** littletechbird. Album inspiration, per the album's X post: "Thank you @kimbramusic & @kanyewest for the inspiration for this." The album was released to streaming platforms (the author's X posts mention Spotify, Apple Music and YouTube Music; distributed by DistroKid).
- **Direction, code, render:** Tempotage, a Grok Bot music-video director.
- **ByteBeat editor:** @vvolhejn (credited in the X post).
- **Tools:** Python, numpy, PIL, ffmpeg.


## Part of the Neo Tokyo set

- [Formula City (Sierpinski 808)](https://github.com/littletechbird/formula-city-process): ByteBeat, coded line-art city
- [Phosphor Soul](https://github.com/littletechbird/phosphor-soul-process): ByteBeat, coded oscilloscope
- [Jacob's Ladder](https://github.com/littletechbird/jacobs-ladder-process): ByteBeat, coded staircase
- [Night Ride](https://github.com/littletechbird/night-ride-process): Suno song, Blender 3D
- [Soul (4K)](https://github.com/littletechbird/soul-4k-process): Suno song, Blender 3D, native 4K
- [Soul take 2: Canal Walk with lanterns](https://github.com/littletechbird/canal-walk-process): Suno song, coded in Python
- [Soul, album art](https://github.com/littletechbird/soul-album-art-process): Suno song, album art over the track
- [Clown Chase](https://github.com/littletechbird/clown-chase-process): Suno song, Blender
- [Queen](https://github.com/littletechbird/queen-process): Suno song, AI anime clips
- [Birth of Bird](https://github.com/littletechbird/birth-of-bird-amv): the album's anime opener, with its own write-up

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
