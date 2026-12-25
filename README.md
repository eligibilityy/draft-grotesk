# Draft Grotesk

Draft Grotesk is a sans serif typeface for apps, websites and headlines.

This is my personal try at making fonts, and this is the first one I'm confident enough to use in my own work.

Draft Grotesk started with [Inter](https://rsms.me/inter) by [Rasmus Andersson](https://rsms.me) as its structural foundation, though the letterforms, proportions, and details have been heavily modified to create a distinct visual identity.

![Draft Grotesk](misc/readme/intro.png)
![Glyphs](misc/readme/characters.png)

## Download

Get Draft Grotesk from the [releases](https://github.com/eligibilityy/draft-grotesk/releases/latest) page.

| Folder    | Content                                                                      |
| --------- | ---------------------------------------------------------------------------- |
| `desktop` | The fonts to install, as variable fonts or a separate file for each style    |
| `web`     | The same fonts as WOFF2, with a CSS file                                     |

## Design

Draft Grotesk is currently available in 7 different weights, each with an italic.

![Light, Regular, Medium, SemiBold, Bold, ExtraBold and Black](misc/readme/weights.png)

## Features

![Each feature turned off, then on](misc/readme/features.png)

| Feature | What it does                                                                                                                      |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `ss01`  | Rounded punctuation                                                                                                               |
| `ss02`  | Alternative y                                                                                                                     |
| `ss03`  | Disambiguation: Adds serifs to `I` and a tail to `l`, so they don't look alike                                                    |
| `ss04`  | Alternative 6 and 9                                                                                                               |
| `tnum`  | Tabular numbers                                                                                                                   |
| `zero`  | Slashed zero                                                                                                                      |
| `ss05`  | Circled numbers and arrows, as in ① and ②                                                                                         |
| `ss06`  | Solid circled numbers and arrows, as in ❶ and ❷                                                                                   |
| `ss07`  | Slanted R                                                                                                                         |
| `ss08`  | Stroke accents: Turns the hooks of letters like `ç`, `ş`, `ą` and `ę` into short slanted strokes                                  |
| `smcp`  | Turns lowercase letters into small capitals                                                                                       |
| `c2sc`  | Turns capitals, numbers, `&`, `!` and `?` into small capitals                                                                     |
| `case`  | Raises punctuation to the middle of the capitals                                                                                  |
| `frac`  | Fractions, as in 1/2 and 3/4                                                                                                      |
| `sups`  | Superscript numbers                                                                                                               |
| `subs`  | Subscript numbers                                                                                                                 |
| `calt`  | On by default. Raises marks between capitals and between digits, as in A-B and 10:45. Turns `3x4` into 3×4 and `->` into an arrow |

## Languages

Draft Grotesk supports Latin languages including Vietnamese, and Cyrillic. Bulgarian, Serbian and Macedonian text gets its own letter shapes when the language is set, as in `lang="bg"`.

## Web

```css
@font-face {
  font-family: "Draft Grotesk";
  src: url("DraftGrotesk-Variable.woff2") format("woff2");
  font-weight: 300 900;
}

@font-face {
  font-family: "Draft Grotesk";
  src: url("DraftGrotesk-Italic-Variable.woff2") format("woff2");
  font-weight: 300 900;
  font-style: italic;
}
```

## License

[Draft Grotesk is free and open source under the SIL Open Font License 1.1.](LICENSE.txt)
