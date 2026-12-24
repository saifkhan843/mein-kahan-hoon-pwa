# Mein Kahan Hoon (میں کہاں ہوں)
Urdu location finder that shows nearby landmarks and reads them aloud.

## Features
- Your location on a map, shareable on WhatsApp
- Nearby landmarks from OpenStreetMap
- Destination search with road distance, estimated driving time and route on a map (Nominatim, OSRM)
- Gemini writes a short Urdu description; gTTS reads it aloud
- Speak the destination in Urdu or Pashto (Gemini); optional written Pashto description and hear the distance and time (gTTS)
- Tourist mode: nearby sights and hotels, and a "show the driver" card in Urdu and Pashto
- Estimated fare from road distance, using editable example rates

## Run
1. `pip install -r requirements.txt`
2. Add `GEMINI_API_KEY = "your-key"` to `.streamlit/secrets.toml` (never commit it)
3. `streamlit run app.py`

## Limits
Driving time excludes live traffic; route safety is not assessed. No turn-by-turn directions. Landmarks depend on OpenStreetMap coverage.
Your coordinates are sent to OpenStreetMap's Overpass service to find landmarks.
