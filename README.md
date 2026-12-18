<p align="center"><img src="screenshots/icon.png" width="96" alt="Idea Orbit app icon"></p>
<h1 align="center">Idea Orbit</h1>
<p align="center"><b>Mind maps where ideas orbit their parent.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Idea Orbit screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Idea Orbit screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Idea Orbit screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Idea Orbit screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Idea Orbit screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Idea Orbit screen 6"></p>

## About

Idea Orbit is a mind map built for thinking on a phone. Start with a central idea, tap to add children and siblings, and watch them settle into rings around their parent automatically.

Drag ideas to rearrange them, pan and zoom the canvas, collapse branches to focus, color a whole branch with one tap, and search to highlight matching ideas. Undo and redo keep experiments safe. When you’re done, copy the map as a Markdown outline for notes, docs or a project plan, or save several maps and switch between them.

The home screen shows a 3D planet with its moons, each moon a branch of your current map.

## Features

- Radial auto-layout around the central idea
- Add child or sibling ideas in one tap
- Drag, pan, pinch to zoom
- Collapse branches and color them
- Search with highlights
- Undo and redo
- Multiple maps and Markdown outline export
- 3D planet with orbiting moons

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/idea-orbit/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/idea-orbit.git
cd idea-orbit
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.ideaorbit` |
| Category keywords | mind map, brainstorm, outline, ideas, planning, thinking |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
