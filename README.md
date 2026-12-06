# Inside the Meadow — listening visualizer

The painted Posidonia meadow responds to the recording "What Happens After I Leave the Water":

- **Diver breathing (0:00–0:20):** small stars twinkle on the leaves.
- **Boat (about 0:20–0:47, 66 Hz):** the seabed stretches outward like an elastic sheet, overshooting and settling, and the leaves sway deeper.
- **Fish groans (0:50–end, 276 Hz):** the leaves swell slightly while the fish groan, and shiver at the start of each groan.
- **Snapping shrimp (5 kHz), throughout:** cream specks on the leaves twinkle with the crackle.
- Small yellow fish swim slow laps through, over and around the meadow the whole time.

The sound bands are pre-computed from the recording (`bands.json`), so it behaves the same in every browser.

## Files
- `index.html`: the app
- `meadow.mp3`: the recording (192 kbps)
- `bands.json`: sound levels in the three bands plus breath, 30 values per second
- `scene.json`: layer positions and sparkle points
- `img/`: the painted layers and their glow halos

## GitHub Pages
1. Create a public repository, e.g. `InsideTheMeadow`, and upload all the files and the `img` folder.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and click **Save**.

## StoryMaps
Paste this **iframe code**, not the plain link. Without `allow="autoplay"`, StoryMaps mutes the sound:

```html
<iframe src="https://omuhamago-ops.github.io/InsideTheMeadow/" width="100%" height="520" style="border:0" allow="autoplay; encrypted-media; fullscreen" allowfullscreen></iframe>
```

Change the address to match your repository name.
