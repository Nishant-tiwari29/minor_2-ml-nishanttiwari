# Minor2 — ASCII Art Reconstruction

This repository contains a small Python script that reconstructs ASCII art from run-length encoded data.

Files
- `minor_2.py`: Constructs and prints ASCII art from the `analyzed_data` RLE structure.

Run
```bash
python minor_2.py
```

Notes
- The `analyzed_data` variable is a list of rows, where each row is a list of `(count, symbol)` tuples.
- The script decodes these tuples and prints each reconstructed line to stdout.
