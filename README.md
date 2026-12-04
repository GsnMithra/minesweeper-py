# minesweeper-py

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
