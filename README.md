# my-presentations

Slides and posters by Adriano Rutz, published as a [Quarto](https://quarto.org/) website at
<https://adafede.github.io/my-presentations>.

## Layout

- `<date>_<PLACE>.qmd`: metadata and page for one event. `index.qmd` lists them and maps those with a `location`.
- `<date>_<place>/`: the slides, and any queries used in them.
- `_cache/geocache.json`: coordinates of known locations. A new location is looked up on Nominatim and added here if found; otherwise it is left off the map and retried on the next render.
- `copy_dirs.sh`: copies the top-level directories into `_site/`, as Quarto only renders the `.qmd` files.
- `postrender.py`: run by Quarto after rendering. Adds the Simple Analytics pixel to each page except `talk_map.html`, which is embedded in the index.

## Build

Requires [uv](https://docs.astral.sh/uv/) and the Quarto CLI.

```bash
bash copy_dirs.sh
uv run quarto render
bash copy_dirs.sh
```

The first copy creates `_site/`, where `index.qmd` writes its map. The second restores anything the render removed.
`.github/workflows/publish.yml` runs the same steps and deploys `_site/` to GitHub Pages on each push to `main`.

## Add a presentation

Put the files in a new `<date>_<place>/` directory, then copy an existing `.qmd` and edit its metadata and links.

## License

[CC BY-SA 4.0](LICENSE)
