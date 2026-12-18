# Chrome button

A recreation of Chrome's toolbar menu button, whose three dots turn into the Chrome logo. It is
one inline SVG and one stylesheet, with no dependencies and no build step.

<img src="./preview.svg" alt="Three vertical dots, and the Chrome logo they turn into" width="480" />

**[Watch the video](https://www.youtube.com/watch?v=XF7UVD4OTqU)** · **[Live demo](https://githyperplexed.github.io/chrome-button/)**

## Run it

Open `index.html` in a browser and click the button.

## How it works

1. **Two dots from one circle.** The top and bottom dots are a single `<circle>` with
   `pathLength="360"`, so dash lengths are in degrees. A `stroke-dasharray` of `0 180` with
   round caps draws a zero-length dash every half turn: two dots.
2. **Dots to bands.** Animating the dash array to `130 50`, and `stroke-dashoffset` with it,
   stretches each dot into a 130° arc.
3. **The swap.** Half way through, the bands are hidden and a full ring, cut into the logo's
   three legs by a mask of three slits, is shown in the same frame. The bands are whole by
   then, so all that changes is two segments becoming three.
4. **Rotate and scale.** Meanwhile the ring makes half a turn, the whole icon scales from
   `0.8` to `1`, and the middle dot grows into the logo's centre.
5. **Closing carries on forward.** The ring makes another half turn the same way instead of
   rewinding. Two CSS states can only go there and back, so the script counts toggles in
   `--turns` and the ring's angle is `--turns × -180deg`, which only ever goes down.

The script is a few lines: it flips `aria-pressed` and adds one to `--turns`. Everything else
is CSS transitions.

## Tuning

Custom properties on `.chrome-button` in `style.css`:

| Property       | Default   | What it sets                                             |
| -------------- | --------- | -------------------------------------------------------- |
| `--color`      | `#e8e8e8` | Colour of the icon                                       |
| `--duration`   | `300ms`   | Length of the whole transition                           |
| `--rest-scale` | `0.8`     | Size of the three dots, relative to the logo             |
| `--gap`        | `22`      | Width of the slits and the gap around the centre         |
| `--ease`       | see file  | The main curve. `--ease-late` has to be redone to match. |

## The video and this repo

The video builds the effect against the clock, so it takes shortcuts. It downloads a Chrome
icon and swaps it in for the SVG half way through by flipping `visibility`, which needs a
wrapper around both to carry the rotation and scale, and its close is the open played
backwards.

This repo is the finished version, closer to the real button. The logo is built into the same
SVG, so there is no second file and no wrapper, and closing carries on forward as Chrome's
does.

## License

[MIT](./LICENSE). Not affiliated with Google. Chrome and the Chrome logo are trademarks of
Google LLC.
