# Vesper

A spatial desktop that runs in a browser tab, in one HTML file of about 90 KB. Point, pinch, and hang windows in the space around you. Vesper is an original project. It is not made by Apple, does not run visionOS, and does not include Apple services.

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
| Move a window | Drag its tab | Pinch the tab and move | Same |
| Scroll | Wheel or drag | Pinch and move | Pinch and move |
| Resize | Drag the corner | Pinch with two hands | Pinch with two hands |
| Open Apps | `H` | Hold a fist | Squeeze, or the shelf |
| Look around | Drag empty space | Pinch empty space and move | Turn your head |

"Head and pinch" in the Space app aims with your head and selects with a pinch.

## Apps

Reader, Photos, Cinema, Desktop, Music, Notes, Weather, Maps, Clock, Calculator, Orrery, Sketch, Breathe, Space.

## Network and privacy

Webcam video is processed in the browser and is not uploaded. Hand tracking (MediaPipe) is downloaded on first use. Reader uses Wikipedia, Weather uses Open-Meteo, and Maps uses OpenStreetMap. Notes and settings stay in the browser.

Icons are from Lucide. See `THIRD_PARTY.md`.
