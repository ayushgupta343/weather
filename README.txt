ATMOS WEATHER APP
=================

CONTENTS
--------
- index.html: complete responsive weather app
- videos/: place your MP4 background clips here
- videos/README.txt: exact filenames and setup notes

RUN
---
1. Extract the ZIP.
2. Open the extracted ATMOS_Weather_App folder in VS Code.
3. Open index.html with the VS Code Live Server extension.
   (You can also open index.html directly in a modern browser.)
4. Search for a city, e.g. Hyderabad, London or Tokyo.

WEATHER DATA
------------
Uses the free Open-Meteo geocoding and forecast APIs. No API key is required.
An internet connection is required for city search and current weather data.

VIDEO BACKGROUNDS
-----------------
The app is fully functional without video files: it displays a scene-specific
cinematic gradient fallback instead of a blank/dark screen.

For real-life looping footage, add your own properly licensed MP4 clips to
the videos folder using the exact filenames listed in videos/README.txt.
The app automatically attempts to load the matching clip.

WEATHER SCENE RULES
-------------------
- Temperature below 5 C or snow code: winter
- Rain / drizzle / showers / thunderstorm: rain
- After sunset: night
- Wind speed at least 30 km/h (during daytime): wind
- Otherwise: summer/daytime

Wind streak overlay appears when wind speed is at least 20 km/h, regardless
of the main scene.

TROUBLESHOOTING
---------------
- If weather does not load, check your internet connection.
- If a city is not found, try a nearby larger city or check spelling.
- If a video is not shown, confirm its filename and folder location.
- Video playback can be restricted by browser settings; videos are muted
  and configured for autoplay, loop and inline playback.
