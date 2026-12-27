# Find My Event

An unofficial phone wayfinding page for MASCON at McCormick Place and the Hyatt Regency in Chicago.
Pick an event, room or booth, say where you are, and follow the steps on the map, read aloud if you like.

- `index.html`: the whole app.
- `voice/`: ElevenLabs recordings (voice: Sarah, model: eleven_v4). Directions are whole sentences; booth numbers are separate clips. `index.json` maps each phrase to its audio file, first byte and length.

Playing the recordings needs no API key. If one is missing or can't load, the page falls back to the device's own voice.
After changing a place name or the wording of a direction, record the new phrases and update `index.json`.

To run it locally, from this folder: `python3 -m http.server`, then open http://localhost:8000.
