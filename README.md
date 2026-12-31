# Behind The Pins

**There is someone behind these pins.**

A wall of more than 21,000 steel pins. Two hands press against it from behind and feel their way. Three knocks. Then a face comes out of the wall, with closed eyes. On the beat, the eyes open. He looks left, he looks right, he smiles. He takes a deep breath and blows a wave through the whole wall. A wink, a last wave of the hand, and the wall is flat again.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 21,306 pins. Each one is pushed out separately, falls back slowly and throws a shadow
- A face and two hands made only of mathematics: there is no 3D model
- He blinks, winks, smiles, turns his head, breathes in and blows
- Hands with five fingers that can bend one by one
- **Your turn:** press `M` and push the pins with your mouse
- Steel with three coloured lights, soft shadows, lens blur
- No image files, no 3D model files, no video footage

## Technologies

Python, NumPy, ModernGL (OpenGL 3.3, GLSL), Pillow and pygame-ce.

## Dependencies

Python 3.10 or newer, a graphics card with OpenGL 3.3, and the packages in `requirements.txt`.

## Installation

Unzip `Behind_The_Pins.zip`, open a terminal in the folder and run:

```bash
pip install -r requirements.txt
```

## Run it

```bash
python main.py
```

```bash
python main.py --size 1080 1080    another window size
python main.py --frames out        save every frame as a picture
```

**Slow computer?** Use a smaller window, for example `--size 600 620`.

## Controls

| Control | What it does |
|---|---|
| `M` | You are behind the wall: move the mouse to push the pins. Press again for the story |
| Drag | Turn the wall |
| Mouse wheel | Zoom |
| `1` to `4` | Jump to Hands, Face, Eyes or Breath |
| `Space` | Pause |
| `R` | Start again |
| `Esc` | Close |

The program has no sound: the music in the reel was made separately.

## Project structure

```
Behind_The_Pins/
├── main.py            window and pictures
├── someone.py         the face and the hands, as distances
├── acting.py          what he does, moment by moment
├── wall.py            the pins, the steel, the light
├── requirements.txt
└── README.md
```

## How it works

1. `someone.py` is a formula, a so-called distance function. For every point in space it says how far away the nearest skin is. Round shapes are joined softly, like clay: a skull, a jaw, cheeks, a nose, lips, two lids.
2. For every pin, the graphics card walks from the front to the back until it touches the skin. This gives the depth of the pin.
3. A pin goes out quickly and falls back slowly. That is why every movement leaves a short trace.
4. `acting.py` moves about 30 numbers: how open the eyes are, how wide the smile, how far every finger bends.

## Make it yours

- More or fewer pins: `NX` and `NY` in `wall.py`. Keep `NY` about 1.19 times `NX`
- Another expression: the lines `smile`, `brow` and `eyes` in `acting.py`
- Another person: the numbers in `face` in `someone.py`
- Other metal: `steel` in `wall.py`
