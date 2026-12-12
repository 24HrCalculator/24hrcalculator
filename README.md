# 24-Hour Time Calculator

A simple, single-page calculator that finds the duration between two times.
Works in 24-hour or 12-hour (AM/PM) format.

## Features
- Toggle between 24-hour and 12-hour modes; entered times convert when you switch
- AM/PM selectors in 12-hour mode
- Handles times that cross midnight (e.g. 22:30 → 06:15 = 7h 45m)
- Auto-formats as you type (type `0700` and get `07:00`)
- Choose a theme color (Indigo, Blue, Teal, Green, Orange, Red, Pink, Purple or Slate); it also recolors the favicon and home-screen icon, and your choice is remembered
- Light and dark mode (follows your system setting)
- Add to your phone's home screen for an app-like icon

## Usage
Open `index.html` in a browser. There's no build step or install.

1. Pick 24-hour or 12-hour at the top.
2. Enter a start and end time (choose AM/PM in 12-hour mode).
3. The duration appears below. Use **Reset Calculator** to clear.
4. Pick a theme color at the bottom of the card.

To get the icon in your theme color on a phone, choose the color first, then use
**Add to Home Screen**. The icon is captured when you add it, so changing the
color later means removing the shortcut and adding it again.

## Tech
Plain HTML and JavaScript with Tailwind CSS (loaded from a CDN) and the Inter
font. Because of the CDN, it needs an internet connection to be styled.

## Files
- `index.html`: the whole app
- `icon.svg`, `apple-touch-icon.png`: default favicon and home-screen icon (used before a theme is applied)
