# Weather_App

A Flutter weather app.

## What it does

Weather_App shows the weather for a city the user searches for. It has a city search box with suggestions, a loading state, an error dialog when a fetch fails, and a fade animation. The weather icon is chosen from the weather description.

The city suggestions are debounced by 300 ms and come from a hardcoded list of 25 US cities. Weather data comes from OpenWeatherMap (`/data/2.5`, metric units).

## Features

- City search with debounced suggestions
- Weather display with an icon based on the weather description
- Loading state
- Error dialog on fetch failure
- Fade animation

## Tech stack

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

- Flutter, Dart SDK `>=3.3.3 <4.0.0`
- `http ^0.13.3`
- `intl ^0.17.0`
- `cupertino_icons`

## How to run

```bash
flutter pub get
flutter run
```

A valid OpenWeatherMap API key is required.

## Screenshots

Screenshots to be added.

## Known limitations

- The existing OpenWeatherMap key is hardcoded in `weather_api.dart`. Rotate that key and move it to config before sharing or showcasing this repo. No key value is included in this README.
- The city list is a hardcoded list of 25 US cities.
- `fetchCities` exists in `weather_api.dart`, but no use of it from `main.dart` was verified.
- The `lib/` folder has only 3 files.
