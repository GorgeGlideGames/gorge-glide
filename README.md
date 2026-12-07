# Gorge Glide

A small browser game inspired by New River Gorge, West Virginia. Fly a chalk bag through the sandstone cliffs in **Field Guide** or **16-bit Arcade** style.

**[Play Gorge Glide](https://gorgeglidegames.github.io/gorge-glide/)**

## How to play

Choose a style, then select **Start run**. Tap the game, press **Space**, or press **Arrow Up** to climb. Clear each pair of cliffs for a point. Your personal best is saved in your browser, and **Share this score** creates a challenge link using your most recent run's score.

The cliffs scroll faster with every point, reaching twice the starting speed at 38 points. From 38 through 62 points, speed stays steady while newly appearing gaps narrow by 2 pixels per point, from 168 to a minimum of 120 pixels. After 62 points, speed increases with every additional point, without a maximum. Gaps already on screen keep their size. Each new run starts at the original speed and gap size.

Personal bests from the previous difficulty have been reset. The reset takes effect when each player loads this version; scores earned in the harder version are saved normally across visits.

## Run locally

The game is self-contained in `index.html`, with no dependencies or build step. Open it in a browser, or serve this folder locally:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Hosting

GitHub Pages can serve the game directly from the root of the `main` branch. The `.nojekyll` file keeps it a plain static site.

