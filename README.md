# Samosa-Superstar-3d
Samosa Superstar 3D is a fun 3D food-catching game! Catch samosas and jalebis, avoid red chillies, collect gold coins, unlock new characters, explore different worlds, and upgrade your powers. Complete levels, beat high scores, and enjoy an exciting gaming adventure!

## Run locally

This project is a static web app. No package installation or build step is required. From the repository root, start a local HTTP server:

```sh
python3 -m http.server 8080
```

Then open `http://localhost:8080/`. You can use the left and right controls to move, or the keyboard arrow keys / `A` and `D`. Press the Dash button, or the Space bar, to dash.

The app uses `index.html` as its entry point and registers `service-worker.js` for offline/PWA support. Because service workers require a secure context or `localhost`, serve the project over HTTP as shown above rather than opening `index.html` with a `file://` URL.
