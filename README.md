# CSS battery animation

A repeating gradient separates the bars. Every two seconds the background expands in six steps, independently of the actual battery level.

## Terminal

Run these commands from the repository root.

```sh
# Python 3 · Press Ctrl+C to stop the server
python -m http.server 8000 --bind 127.0.0.1 --directory "Battery Charging"
```

## Development notes

Open the [local preview](http://127.0.0.1:8000/index.html). In `index.html`, temporarily replace `steps(6)` with `linear`. Watch each bar fill gradually. To change the number of segments, adjust the gradient spacing as well. Compare with [the other version](http://127.0.0.1:8000/index3.html).
