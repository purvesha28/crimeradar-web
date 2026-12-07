# CrimeRadar web (published build)

A published build of the CrimeRadar app, so that the team can open it in a browser:

**https://purvesha28.github.io/crimeradar-web/**

- Add `?demo=1` to the link to use saved answers. There is no wait for the free server: https://purvesha28.github.io/crimeradar-web/?demo=1
- The disaster simulator page: https://purvesha28.github.io/crimeradar-web/simulator.html

This repository holds only the built site. The source, the docs and the credits are in
[Trevorkaaya21/crimeradar](https://github.com/Trevorkaaya21/crimeradar), folder `frontend/`.
This build is from commit `1c58e4f` of `main` (pull request 20: the From and To home, the dock, and car trips).

The app opens on a demo sign-in page: tap **Use the demo account**, then **Sign in**.

The app calls the CrimeRadar API at `https://crimeradar-0dvf.onrender.com`. The free host sleeps when idle, so the first visit can take about a minute.
CrimeRadar is a decision aid, not a guarantee of safety, and not a replacement for 911 or official alerts.

## Update this site

Build the app with this repository's path as the base, then copy the files here.

```bash
cd frontend
npm ci
npm run build -- --base=/crimeradar-web/
```

In Git Bash on Windows, write `MSYS_NO_PATHCONV=1 npm run build -- --base=/crimeradar-web/`. Without it, Git Bash turns `/crimeradar-web/` into a Windows path.

Then replace the files of this repository with the content of `frontend/dist/`, copy `index.html` to `404.html`, keep the empty `.nojekyll` file,
commit and push. GitHub Pages publishes the new files within a few minutes.

## Credits

The authors are listed in the team repository. Map pictures: OpenFreeMap, OpenMapTiles and © OpenStreetMap contributors (ODbL). Type: Fraunces and
Atkinson Hyperlegible Next (SIL Open Font License 1.1, from Fontsource). Map library: MapLibre GL JS (BSD-3-Clause). Crime reports: Seattle Police
Department open data, through the API. The team has not chosen a license for the code yet.
