# 24-Hour Time Calculator

**Live site: https://24hrcalculator.github.io/24hrcalculator/**

A simple, single-page calculator that finds the duration between two times.
Works in 24-hour or 12-hour (AM/PM) format.

## Features
- Toggle between 24-hour and 12-hour modes; entered times convert when you switch
- AM/PM selectors in 12-hour mode
- Handles times that cross midnight (e.g. 22:30 → 06:15 = 7h 45m)
- Auto-formats as you type (type `0700` and get `07:00`)
- Red theme, with a matching favicon and home-screen icon
- Light and dark mode (follows your system setting)
- Add to your phone's home screen for an app-like icon

## Usage
Visit the live site, or open `index.html` in a browser. There's no build step or install.

1. Pick 24-hour or 12-hour at the top.
2. Enter a start and end time (choose AM/PM in 12-hour mode).
3. The duration appears below. Use **Reset Calculator** to clear.

## Tech
Plain HTML and JavaScript with Tailwind CSS (loaded from a CDN) and the Inter
font. Because of the CDN, it needs an internet connection to be styled.

## Files
- `index.html`: the whole app
- `icon.svg`, `apple-touch-icon.png`: favicon and home-screen icon
