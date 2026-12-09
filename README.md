# Stop Alarm

> **Project in progress.** This is an early prototype. Things will change, and some parts are not finished or fully tested yet.

A map-based alarm that wakes you up before your bus stop, on any bus, without needing to book through a particular app.

Pick your stop, choose how far ahead you want to be warned (for example 2 km), and start the trip. The page follows your GPS and, when you get close, shows a full-screen alert with a beeping sound, vibration and a notification.

## Try it

**Live site: https://pram01droid.github.io/bus-stop-alarm/**

- **Demo on a computer:** open `index.html` in a browser and click **Try demo ride**. A simulated bus goes from Howrah Station to Salt Lake Sector V, Kolkata, and the alarm rings 2 km before the stop.
- **Real GPS on a phone:** open the live site on your phone, pick a stop, set a small distance and tap **Start trip**. Allow location and notifications, and keep the page open with the screen on.

## What works now

- Search for a stop (India) or tap the map to drop a pin
- Alert distance slider, 0.3 to 15 km, with a circle on the map
- Live distance, speed and ETA
- Alarm: full-screen alert, sound, vibration, system notification, and "remind me again at 500 m"
- Demo ride for testing without travelling

## Known limits

- It's a web page, so it has to stay open with the screen on. Tracking can stop if the phone is locked or you switch apps.
- Distance is measured in a straight line, not along the road.
- Vibration doesn't work in Safari on iPhone.
- Not yet tested on a real bus trip.

## Planned

- Native Android/iOS app with background location tracking
- Bus route data (GTFS feeds, OpenStreetMap) for "wake me 2 stops before" and better ETAs
- Optional phone-call reminder (Exotel or Twilio) as a backup to the alarm

## Built with

- [Leaflet](https://leafletjs.com) for the map
- Esri World Street Map tiles, with OpenStreetMap data
- [Photon](https://photon.komoot.io) for place search
