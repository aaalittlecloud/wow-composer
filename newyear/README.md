# Happy New Year — a fireworks input box

> One style from the [wow-composer](../README.md) collection.

A fireworks input box: a zero-dependency page where every character you type sets off a firework above the input box.

![Preview](preview.png)

## Run

Double-click `index.html`, or open it from any static server. No build step, no third-party dependencies.

## How to play

- Type in the input box: every character launches a firework. It rises from the top edge of the box and bursts above it, somewhere along the box.
- The character picks the colour and the shape, so the same word always paints the same sky. There are three shapes: a sphere, a peony (a ball of stars with a smaller ball of another colour inside it) and a willow.
- The seven colours are the flame colours of metal salts: sodium, strontium, calcium, barium, copper, potassium and magnesium.
- On New Year's Day eight fireworks go off by themselves when the page opens.
- Nothing is ever drawn in front of the input box. With "reduce motion" enabled in the system, only a still firework is drawn.
- A firework in the top-right corner of the page turns the fireworks off; click it again to turn them back on.

## Use it on your own input box

Copy the `NewYearBox` part of the `<script>` tag in `index.html` (everything up to `window.NewYearBox = …`) into your page, then mount it on your input-box element:

```js
const ny = NewYearBox.mount(document.querySelector('.composer'), {
  zIndex: 60,   // canvas z-index
  colors: ['#FFD76A', '#FF4D4F', '#FF9F43', '#5CFF8F', '#4FD2FF', '#B07CFF', '#F4F6FF'], // any CSS colours
  auto: true,   // launch the New Year's Day volley on open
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

- All sizes scale with "input box width ÷ 1045", the same reference width as the `christmas` style.
- The canvas covers the page and is cut out around the input box's rounded rectangle, so sparks never cross the box.
- A firework is a shell that rises for 0.42 s and bursts into 64–144 sparks. Sparks are drawn additively with a trail that fades towards its start, a coloured head and a white core; they slow down in the air, fall and flicker out. A sphere is a ball of sparks all leaving at one speed, so from the side it shows a bright rim, a sparser middle and long streaks; a peony is a thicker ball drawn as clean dots, with a smaller ball of another colour inside it; a willow lives longer and droops further.
- What counts as "typed" is the text that is new in the field since the last keystroke, so an input method, a paste (six fireworks at most) and deleting text all behave.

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
