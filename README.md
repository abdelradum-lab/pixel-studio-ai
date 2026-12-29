# Pixel Studio AI

A mobile-first creative studio MVP built with React, Vite and Capacitor.

## Included
- Responsive Arabic-first editor workspace
- Add text, rectangles, circles and local images
- Select elements and adjust size, position, text and color
- Export artwork to PNG
- Capacitor Android project foundation

## Run
`npm install`
`npm run dev`

## Android build
`npm run build`
`npx cap add android` (first time)
`npx cap sync android`
`cd android && ./gradlew assembleDebug`

This is an initial prototype, not a complete Canva replacement. AI image/video generation needs a backend and an AI provider; free unlimited generation cannot be guaranteed. Keep API keys on the server, never inside the app.
