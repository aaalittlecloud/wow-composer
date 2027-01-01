# wow-composer

A collection of special input-box styles. Each style is a standalone page: open it and something fun happens on top of the input box. Everything is zero-dependency — double-click `index.html` and play.

## Styles

| Style | Directory | What it does |
| --- | --- | --- |
| Christmas · Let it snow | [`christmas/`](christmas/) | Snow piles up on the top edge of the input box; scoop it, roll snowballs, stack snowmen |
| New Year · Happy New Year | [`newyear/`](newyear/) | Every character typed in the input box sets off a firework above it |
| Spring Festival · festive input box | [`spring/`](spring/) | Lanterns and firecrackers hang beside the input box, a 福 stands on it and red envelopes drift down onto it |

## How to run

Open the directory and double-click `index.html`, or serve the whole repository from any static server and open `<directory>/index.html`.

## Layout

```
wow-composer/
├─ README.md          this file
├─ LICENSE            MIT
├─ .gitignore
├─ christmas/         Christmas · Let it snow
│  ├─ index.html      page and implementation
│  ├─ README.md       how to play, how to integrate, known differences
│  └─ preview.png     preview image
├─ newyear/           New Year · Happy New Year
│  ├─ index.html      page and implementation
│  ├─ README.md       how to play, how to integrate, known differences
│  └─ preview.png     preview image
└─ spring/            Spring Festival · festive input box
   ├─ index.html      page and implementation
   ├─ README.md       how to play, how to integrate, known differences
   └─ preview.png     preview image
```

## Adding a new style

1. Create a directory with an `index.html` (zero dependencies, runs from a double-click), a `README.md` (how to play, how to integrate, known differences) and a `preview.png`.
2. Add a row to the table above.

## Disclaimer

- Every style here is an unofficial recreation or an original demo, made for learning and showcase only. It is not affiliated with, endorsed by, or authorized by any third-party product or company.
- Third-party names and logos belong to their respective owners and are used for identification only.
- The repository contains no third-party original code or assets; all graphics are drawn originally.
- The behaviour is an approximation and may differ from the original in details.
- Provided as is, without any express or implied warranty; use at your own risk.
- If a rights holder finds anything here inappropriate, please contact the author and it will be handled promptly.

## License

[MIT](LICENSE) © 2026 aaalittlecloud

## Credits

Special thanks to **MiniMax M4**: all of the code, shape measurements, browser self-tests and documentation for the `christmas`, `newyear` and `spring` styles were produced by MiniMax M4 in a single conversation with the author.
