# Gorge Glide

A small browser game inspired by New River Gorge, West Virginia. Fly a chalk bag through the sandstone cliffs in **Field Guide** or **16-bit Arcade** style.

**[Play Gorge Glide](https://gorgeglidegames.github.io/gorge-glide/)**

## How to play

Choose a style, then select **Start run**. Tap the game, press **Space**, or press **Arrow Up** to climb. Clear each pair of cliffs for a point. Your personal best is saved in your browser, and **Share best score** creates a challenge link for friends.

The cliffs scroll faster with every point, gradually reaching twice the starting speed. Each new run starts at the original speed.

## Run locally

The game is self-contained in `index.html`, with no dependencies or build step. Open it in a browser, or serve this folder locally:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Hosting

GitHub Pages can serve the game directly from the root of the `main` branch. The `.nojekyll` file keeps it a plain static site.

