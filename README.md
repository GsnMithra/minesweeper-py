<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Minesweeper: Minesweeper in Python with Pygame." src=".github/readme/hero-light.svg">
</picture>

Minesweeper in Python with Pygame.

- A 25×25 board with 25–40 randomly placed mines.
- Left-click reveals a cell. Empty areas open up with a flood fill (`algorithm.py`).
- Right-click places or removes a flag.
- Sprites live in `resources/`. `utils/svg2png.py` converts SVG artwork to PNG.

## Run

```bash
pip install pygame
python minesweeper.py
```

## License

MIT
