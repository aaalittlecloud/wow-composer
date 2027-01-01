# Happy New Year — a fireworks input box

> One style from the [wow-composer](../README.md) collection.

A fireworks input box: a zero-dependency page where every three bytes you type set off a firework above the input box.

![Preview](preview.png)

## Run

Double-click `index.html`, or open it from any static server. No build step, no third-party dependencies.

## How to play

- Type in the input box: every three bytes of text launch a firework (three letters, or one Chinese character). It rises from the top edge of the box and bursts above it, somewhere along the box.
- Each firework has a random type and colour. There are five types: a chrysanthemum (a ball of stars with long streaks), a peony (a ball of clean dots with a smaller ball of another colour inside it), a willow (gold stars that droop), a palm (a few gold arms that shoot up, spread out and arch over, each shedding a plume of sparks) and a strobe (a cloud of stars that blink). Willows and palms burn gold and strobes are white; the other types take the character's colour.
- The seven colours are the flame colours of metal salts: sodium, strontium, calcium, barium, copper, potassium and magnesium.
- About a third of the fireworks are small, low and dim, as if far away, so the sky has depth.
- On New Year's Day a show of about 15 seconds goes off by itself when the page opens: seven flights of shells, fired in quick irregular succession with a short pause between flights, from distant shells to the climax and a last palm.
- Nothing is ever drawn in front of the input box. With "reduce motion" enabled in the system, only a still firework is drawn.
- A firework in the top-right corner of the page turns the fireworks off; click it again to turn them back on.

## Use it on your own input box

Copy the `NewYearBox` part of the `<script>` tag in `index.html` (everything up to `window.NewYearBox = …`) into your page, then mount it on your input-box element:

```js
const ny = NewYearBox.mount(document.querySelector('.composer'), {
  zIndex: 60,   // canvas z-index
  colors: ['#FFD76A', '#FF4D4F', '#FF9F43', '#5CFF8F', '#4FD2FF', '#B07CFF', '#F4F6FF'], // any CSS colours
  auto: true,   // launch the New Year's Day show on open
});
// ny.destroy();  // unmount
```

The switch in the demo page is not part of `NewYearBox`: it calls `destroy()` and `mount()`.

## Layout

```
newyear/
├─ index.html    page and NewYearBox implementation (zero dependencies)
├─ preview.png   preview screenshot
└─ README.md
```

## Implementation notes

- All sizes scale with "input box width ÷ 869", the width the firework sizes were tuned at.
- The demo page follows the original screenshot: the input box is 656 × 102 px with 12 px corners. Hit areas of at least 44 px and a keyboard focus ring follow Apple's Human Interface Guidelines.
- The canvas covers the page and is cut out around the input box's rounded rectangle, so sparks never cross the box. It is capped at about four megapixels and stretched by CSS, so a large or dense screen stays smooth; a star's head is drawn once per colour and then stamped.
- A firework is a shell that rises for 0.42 s and bursts into 7–150 stars. Stars are drawn additively with a trail, a coloured head and a white core; they slow down in the air, fall and flicker out. Each type gives its stars their own speed, air drag, gravity and trail: a chrysanthemum's stars all leave at one speed, so from the side the ball shows a bright rim, a sparser middle and long streaks; a peony is a thicker ball drawn as clean dots, with a smaller ball of another colour inside it; a willow's stars burn long and droop; a palm's arms rise, spread and arch over, shedding a plume of small sparks along their path; a strobe's stars blink on and off as they drift down.
- The New Year's Day show is a list of shells (second, place along the box, type, colour, size, height) fired in flights with a pause between them; every shell is fired a little off its place in the list, so no two shows are the same. A small shell is drawn with fewer, smaller and dimmer stars, as a distant one.
- What counts as "typed" is the text that is new in the field since the last keystroke, so an input method, a paste (six fireworks at most) and deleting text all behave. Its length is counted in UTF-8 bytes, three bytes make one firework, and what is left over waits for the next keystroke.

## Known differences

- This style is an original design; unlike `christmas`, there is no original recording to compare it with.
- The colours are the flame colours commonly given for the seven salts; they are not measured from real fireworks.

## Disclaimer

- **Unofficial.** This project is an independent demo, made for learning and demonstration only. It is not affiliated with, endorsed by, or authorized by any third-party product or company.
- **No third-party code or assets.** The code was written from scratch and all graphics are drawn originally.
- **Trademarks belong to their owners.** Any third-party names and logos belong to their respective owners and are used for identification only.
- **Provided as is.** No express or implied warranty; use at your own risk.
- **Rights holder objections.** If a rights holder finds this project inappropriate, please contact the author and it will be handled promptly.

## License

[MIT](../LICENSE) © 2026 aaalittlecloud

## Credits

Special thanks to **MiniMax M4**: all of the code, browser self-tests and documentation for this style were produced by MiniMax M4 in a single conversation with the author.
