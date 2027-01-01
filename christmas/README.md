# Let it snow — a snowy input box

> One style from the [wow-composer](../README.md) collection.

A snowy input box: a zero-dependency page where snowflakes pile up on the top edge of the input box, and you can scoop snow, roll snowballs and stack snowmen.

![Preview](preview.png)

## Run

Double-click `index.html`, or open it from any static server. No build step, no third-party dependencies.

## How to play

- Snow falls and slowly builds a layer on the top edge of the input box; it takes about half a minute to fill up.
- Press and hold on the snow to pack a snowball; drag it along the snow surface and it eats the snow in its path and grows as it rolls, up to a largest size. The path it leaves is bare. Only a ball in hand eats snow: once you let go it just rests where it lands.
- Release to throw it with the cursor's velocity; a snowball that lands on the snow bursts into a heap and sprays crumbs.
- Hold a small snowball above a big one (or above a snowman) and release to stack it, up to three tiers.
- A ball too big to sit steadily, or a fourth tier of any size: the whole stack collapses into a heap with a few crumbs.
- A snowball that hits a snowman: the head drops back onto the snow as a plain snowball and stays where it lands, while the body and the ball that hit it burst into crumbs; press down on a snowman's head long enough and it collapses into a mound with a small peak beside it. A snowball in hand is carried past or through snowmen without touching them; pressed down through one, from above its head to the top edge of the input box, it collapses it into a mound. When the snow under a snowman is rolled away, it drops at once.
- A snowball rolled past either end of the input box falls off; a snowball in hand can be dragged below the top edge of the input box and then stays on the ground: it is let go only at the two ends, when the cursor goes below the middle of the box there; cleared snow slowly builds back up; a collapsed snowman never grows back.
- A snowflake in the top-right corner of the page turns the snow off; click it again to turn it back on.

## Use it on your own input box

Copy the `SnowBox` part of the `<script>` tag in `index.html` (everything up to `window.SnowBox = …`) into your page, then mount it on your input-box element:

```js
const snow = SnowBox.mount(document.querySelector('.composer'), {
  snowfall: 1,    // snowfall intensity multiplier
  prewarm: 0,     // fraction of snow already present at start, 0–1; 0 starts bare
  zIndex: 60,     // canvas z-index
});
// snow.destroy();  // unmount
```

The snowflake in the demo page is not part of `SnowBox`: it calls `destroy()` and `mount()`.

Override the snow colours with CSS variables: `--snow`, `--snow-grain`, `--snow-shadow`, `--snow-edge`, `--snow-flake`, `--snow-flake-dim`, `--snow-flake-edge`, `--snow-face`, `--snow-twig`, `--snow-shade`, `--snow-nose`, `--snow-scarf`. With "reduce motion" enabled in the system, only the static scene is shown: no falling snow, no snow build-up.

## Layout

```
christmas/
├─ index.html    page and SnowBox implementation (zero dependencies)
├─ preview.png   preview screenshot
└─ README.md
```

## Implementation notes

- All sizes scale with "input box width ÷ 1045"; 1045 is the pixel width of the input box in the original demo recording, which is 1.6× the size on the page (the box is 656 px wide).
- The demo page follows the original screenshot: the input box is 656 × 102 px with 12 px corners. Hit areas of at least 44 px and a keyboard focus ring follow Apple's Human Interface Guidelines.
- The snow layer lies on the flat part of the input box's top edge only: it stops where the rounded corners begin. Balls follow the top outline round the corners and roll off the side. The corner radius is read from the element's computed style.
- The snow layer is a one-dimensional height field, one thickness per column, with angle-of-repose slumping and corner rounding.
- A snowball is a circle with area. A ball in hand that is dragged along sits on the top edge of the input box and eats the snow inside its own body, so the path behind it is bare; half of the snow it eats becomes its own volume. A ball that stands still, or one that has been let go, rests in the snow. A snowball grows up to a largest radius of 50 px times the size scale; the biggest ball in the original video is about 45 px in radius.
- The head of a knocked-down snowman rests a little sunk into plain snow; dropped onto a heap, it sinks through it to the top edge of the input box, as in the original.
- A held ball is carried past or through snowmen without touching them; pressing it down through a snowman, from above its head to the top edge of the input box, collapses the snowman into a mound. A snowman stands on the snow surface under it and drops at once when that snow is rolled away.
- A snowman is a stack of two or three balls; a collapsed snowman never regrows.

## Known differences

- The original only ever appeared in a public demo video of about 8 seconds. This project was written from public descriptions and from measurements of that video; there is no original code.
- The arms of a three-tier snowman grow from the middle ball, based on the three-tier snowman with the red scarf in the original video.
- Heap shapes (the low dome of a landed ball, the broad heap with a small peak of a collapse) and the knock-down and press-to-collapse sequences were calibrated against frame-by-frame captures of the original; the rate at which cleared snow builds back up is our own choice.
- The scarf appears about half the time and the face looks toward the middle of the input box, based on the four snowmen in the video.
- The peak of a collapsed snowman forms on the side behind it (away from the middle of the input box). The video shows one collapse only, of a snowman on the right that faces the middle.

## Disclaimer

- **Unofficial.** This project is an independent re-creation, made for learning and demonstration only. It is not affiliated with, endorsed by, or authorized by any third-party product or company.
- **No original code or assets.** The original is closed source. This project's code was written from scratch and the snowmen and other graphics are drawn originally; it contains none of the original code, images, fonts or video.
- **Trademarks belong to their owners.** Any third-party names and logos belong to their respective owners and are used for identification only.
- **The behaviour is an approximation.** Details may differ from the original; consistency is not guaranteed.
- **Provided as is.** No express or implied warranty; use at your own risk.
- **Rights holder objections.** If a rights holder finds this project inappropriate, please contact the author and it will be handled promptly.

## License

[MIT](../LICENSE) © 2026 aaalittlecloud

## Credits

Special thanks to **MiniMax M4**: all of the code, shape measurements, browser self-tests and documentation for this project were produced by MiniMax M4 in a single conversation with the author.
