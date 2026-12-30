# Vesper

A spatial desktop that runs in a browser tab, in one HTML file of about 90 KB. Point, pinch, and hang windows in the space around you. Vesper is an original project. It is not made by Apple, does not run visionOS, and does not include Apple services.

![The Apps view over a lake at dusk](docs/apps.jpg)

## Run it

Open `index.html` in Chrome or Edge, or serve the folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`. A headset needs an `https` address.

## Controls

| | Mouse | Hand (webcam) | Headset |
|---|---|---|---|
| Select | Click | Pinch | Pinch or trigger |
| Move a window | Drag its tab or the bar below it | Pinch the tab or bar and move | Same |
| Scroll | Wheel or drag | Pinch and move | Pinch and move |
| Resize | Drag the corner | Pinch with two hands | Pinch with two hands |
| Open Apps | `H` | Hold a fist | Squeeze, or the shelf |
| Look around | Drag empty space | Pinch empty space and move | Turn your head |

Choose "Look and pinch" at the start to aim with your head and select with a pinch. On a keyboard, `[` and `]` change the immersion and `R` recenters. Interface sounds can be turned off in Space.

## Phone in a viewer

On a phone, "Phone in a viewer" splits the screen for a cardboard-style viewer. The motion sensors turn the view, the back camera shows the room, and you pinch windows with your own hand. It needs an `https` address, plus camera and motion access. There is no lens correction yet.

## In use

**Windows in the space around you.** Each one stays where you leave it and turns to face you.

![Photos and Clock windows in a mountain meadow](docs/windows.jpg)

**Hands through a webcam.** The panel at the top right shows the hands being tracked, and each hand gets its own cursor.

![Two tracked hands pointing at the Apps view](docs/hands.jpg)

**3D objects.** Orrery sets a model of the solar system in front of you.

![Orrery under an aurora](docs/orrery.jpg)

## Apps

Reader, Photos, Cinema, Desktop, Music, Notes, Weather, Maps, Clock, Calculator, Orrery, Sketch, Breathe, Space.

## Size

The page itself is about 100 KB. Hand tracking downloads about 10 MB the first time it is used, and head aiming about 4 MB more.

## Realism

Each place lights the windows and objects in it and has its own quiet sound, made in the browser. With the webcam view on, or with a phone in a viewer, your real hands pass in front of the windows. Sounds and movement can be turned off in Space.

## Network and privacy

Webcam video is processed in the browser and is not uploaded. Hand tracking (MediaPipe) is downloaded on first use. Reader uses Wikipedia, Weather uses Open-Meteo, and Maps uses OpenStreetMap. Notes and settings stay in the browser.

Icons are from Lucide. See `THIRD_PARTY.md`.
