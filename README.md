# react-native-enriched-markdown draws web math as MathML alone, which Chrome draws without `\mathbf`'s bold and with `aligned`'s columns apart

- react-native-enriched-markdown 1.2.0, and `main` at bae46c1, whose renderer asks KaTeX for the same output
- katex 0.19.1
- Expo SDK 59 (expo 59.0.7, react-native-web 0.22.0)
- Chrome 158 on Linux

## Steps

1. `npm install`
2. `npx expo start --web`, and open the page in Chrome.
3. For comparison, the same app on Android: `npx expo run:android`.

## Expected

The formulas look as they do on Android, which draws them with RaTeX in KaTeX's fonts (`android.png`): **v** bold, Maxwell's equations lined up at their = signs, the parentheses as tall as the matrix, the hat centered over H.

## Actual

In Chrome (`web.png`):

- **v**, which KaTeX writes as `<mi mathvariant="bold">v</mi>`, is italic at regular weight, like a plain `$v$`: its computed `font-weight` is 400.
- Each column of the `aligned` block is centered, though its `<mtable>` says `columnalign="right left right left"`, so the = signs don't line up and the columns stand apart.
- The parentheses around the matrix are one line tall, and the hat over H sits off its center.

| Chrome | Android |
| - | - |
| <img src="web.png" width="400" /> | <img src="android.png" width="400" /> |

## Cause

`src/web/renderers/KaTeXRenderer.tsx` calls `katex.renderToString` with `output: 'mathml'`, overriding KaTeX's default, `htmlAndMathml`, which draws the formula in HTML with KaTeX's own stylesheet and fonts and keeps the MathML in the page for screen readers. `docs-md/LATEX_MATH.md` gives MathML as the design: "MathML output mode, which browsers render natively".

Chrome draws MathML by MathML Core, which honors `mathvariant` only as `normal` and has no `columnalign`, and it draws `<math>` in the `math` font family. KaTeX has both open: https://github.com/KaTeX/KaTeX/issues/4043 for the bold and https://github.com/KaTeX/KaTeX/issues/3823 for `aligned`.

KaTeX's stylesheet doesn't change it. With `import 'katex/dist/katex.min.css'` and KaTeX's fonts served from `public/fonts/`, Chrome draws the same: the stylesheet and `KaTeX_Main` load, `<math>`'s font family stays `math`, and the bold `<mi>`'s weight stays 400.

With `output: 'htmlAndMathml'` in the renderer, the stylesheet and the fonts, Chrome draws every formula as Android does (`web-html-and-mathml.png`): **v** in `KaTeX_Main` at weight 700, the equations aligned, the parentheses stretched, the hat centered. KaTeX marks the HTML `aria-hidden="true"` and keeps the MathML beside it.

<img src="web-html-and-mathml.png" width="400" />

How the stylesheet and the fonts reach an app is a choice for the library. Expo's CSS bundling doesn't serve the fonts the stylesheet names by relative `url()`: importing it here prints "Importing local resources in CSS is not supported yet" for each, and Chrome then fails to decode the page it gets back for `/fonts/KaTeX_Main-Regular.woff2`, which is why this test served them from `public/fonts/`.
