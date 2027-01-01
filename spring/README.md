# Spring Festival — a festive input box

> One style from the [wow-composer](../README.md) collection.

A Spring Festival input box: a zero-dependency page where a lantern and a string of firecrackers hang at each end of the input box, a 福 paper stands on its top edge and red envelopes drift down onto it.

![Preview](preview.png)

## Run

Double-click `index.html`, or open it from any static server. No build step, no third-party dependencies.

## How to play

- Click a string of firecrackers to light it: the fuse burns from the bottom, the firecrackers pop one after another with a flash, sparks, red paper and a little smoke, and a new string is hung a few seconds later.
- Click a lantern to turn its light on or off. Brushing past it with the pointer makes it swing.
- Click the 福 on the top edge and it turns upside down (倒福, "the blessing has arrived"); click again and it turns back.
- Red envelopes drift down and stand on the top edge, eight in all. Click one and it opens: a gold coin pops out, and it does not come back.
- On Spring Festival Eve and on the first day of the lunar year the celebration starts by itself: the lanterns swing, the 福 turns over and both strings go off.
- A lantern in the top-right corner of the page turns the decorations off; click it again to turn them back on.
- With "reduce motion" enabled in the system, only the still scene is shown; clicks still work, without animation.

## Use it on your own input box

Copy the `SpringBox` part of the `<script>` tag in `index.html` (everything up to `window.SpringBox = …`) into your page, then mount it on your input-box element:

```js
const fest = SpringBox.mount(document.querySelector('.composer'), {
  zIndex: 60,   // canvas z-index
  auto: true,   // start the celebration by itself on the festival days
});
// fest.destroy();  // unmount
```

The switch in the demo page is not part of `SpringBox`: it calls `destroy()` and `mount()`.

Override the decoration colours with CSS variables: `--fest-red`, `--fest-red-dark`, `--fest-gold`, `--fest-cord`, `--fest-paper`, `--fest-ink`, `--fest-label`, `--fest-smoke`.

## Layout

```
spring/
├─ index.html    page and SpringBox implementation (zero dependencies)
├─ preview.png   preview screenshot
└─ README.md
```

## Implementation notes

- All sizes scale with "input box width ÷ 656".
- The demo page follows the original screenshot of the chat page: the input box is 656 × 102 px with 12 px corners. Hit areas of at least 44 px and a keyboard focus ring follow Apple's Human Interface Guidelines.
- The canvas covers the page, is capped at about four megapixels and is redrawn only while something moves.
- A lantern and the string under it swing as two pendulums, the lower one driven by the upper. Brushing past a lantern, clicking it and every pop add a little velocity.
- Red paper and gold leaf are light: they slow down, flutter, and come to rest on the top edge only when they fall onto it from above. The input box is solid, so scraps that fly towards it bounce off its side and fall beside it.
- The 福 is drawn with the brush fonts of the system (STXingkai, STKaiti, KaiTi, …) and falls back to any CJK font.
- The festival days come from a small table of the first day of the lunar year for 2024–2040; outside those years nothing starts by itself.

## Known differences

- This style is an original design; unlike `christmas`, there is no original recording to compare it with.
- The lanterns, firecrackers and envelopes are drawn from scratch and move by simple physics; they are illustrations, not simulations.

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
