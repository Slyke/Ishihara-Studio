# Ishihara Studio

**[Open Ishihara Studio on GitHub Pages](https://slyke.github.io/Ishihara-Studio/)**

Create round or square Ishihara-style plates from text and images, compare color vision simulations, and export PNG or SVG. [Try a two-message plate](https://slyke.github.io/Ishihara-Studio/?mode=dual&text=74&text2=16&vision=deutan).

To use the generator offline, download [index.html](./index.html) and open it in a modern browser. The file includes its own CSS, JavaScript and icons. It needs no npm packages, build step or backend.

## Create a plate

1. Choose **Circle** for up to eight characters or **Square** for up to 144 characters with line breaks. Squares automatically fit the dots to the message. Move **Dot size** to override Auto, down to 20%.
2. Choose **Text** or **Image**. For an image, use **Black & white** for filled shapes or **Contours** for outlines. Adjust the threshold and check the thumbnail. Images stay in your browser.
3. To add lettering to an image, type in **Add text**. Choose the placement and size. **Contrast** swaps the pattern and background under the letters. **Fill** draws them into the pattern. **Cut out** removes them.
4. Pick a vision type and mode. **Standard** aims to hide the pattern from the selected vision type. **Reverse** uses color variation to camouflage a subtler pattern that becomes clearer in the simulation. **Dual** puts two messages into one plate.
5. Choose **Simulated** or drag the divider in **Split**. The **Severity** slider affects only the preview. Use **Shuffle** for a new arrangement or expand the preview to hide the answer.
6. Export a 2048 × 2048 PNG or an SVG of editable circles. Both save the original colors and the current preview background. For a white background, choose the D4rk theme and Light mode under **Appearance**.

## Put two messages on one plate

1. Select **Dual** and a color blindness type. Start with **Deuteranopia** and short, distinct messages.
2. Under **First · typical vision**, type `74` or choose an image. Under **Second · deuteranopia**, type `16`. Each message has the same character limit for the selected shape.
3. Switch between [Original](https://slyke.github.io/Ishihara-Studio/?mode=dual&text=74&text2=16&vision=deutan) and [Simulated at 100% severity](https://slyke.github.io/Ishihara-Studio/?mode=dual&text=74&text2=16&vision=deutan&view=simulated&severity=100). The intended readings are **74** and **16**. Both come from the colors of the same dots, including where the messages overlap.
4. Adjust **First strength** and **Second strength** independently. If the second message is too obvious in Original, lower its strength. If either message has gaps, reduce **Dot size** or try **Shuffle**. At partial severity, parts of both messages may be visible.

## Share a preset

Choose **Preset link** in the header, then **Copy link**. The URL includes the current settings and dot seed. Edit the plate and copy a fresh link to share changes. Opening a preset leaves saved appearance preferences intact. When using a downloaded copy, the generated link opens the public GitHub Pages app.

**Both messages are readable in the URL.** Share the exported PNG or SVG for a puzzle. Image presets include processing settings and any caption, so the recipient must select the same local image to reproduce the plate. Font availability can change letter shapes across devices.

### Query parameters

Add parameters after `?` and separate them with `&`. Use `+` or `%20` for spaces, `%0A` for a line break, `%2B` for a literal plus sign, and `%26` for an ampersand.

- [Compare YES and NO with a draggable divider](https://slyke.github.io/Ishihara-Studio/?mode=dual&text=YES&text2=NO&vision=protan&strength=90&strength2=80&view=split&split=50&seed=42)
- [Try two multiline messages on a square](https://slyke.github.io/Ishihara-Studio/?shape=square&text=GOOD%0AMORNING&text2=GOOD%0ANIGHT&scale=auto&vision=deutan)
- [Preview a reverse plate](https://slyke.github.io/Ishihara-Studio/?mode=reverse&text=42&vision=tritan&view=simulated&severity=100)

| Parameter | Values and behavior |
| --- | --- |
| `mode` | `standard`, `reverse`, or `dual`. Supplying `text2` without a mode selects Dual. |
| `text`, `text2` | First and second messages. Defaults are `74` and `16`. |
| `shape` | `circle` or `square`. Without a shape, longer or multiline text selects Square. Explicit limits are 8 and 144 characters respectively. |
| `vision` | `deutan` (default), `protan`, `tritan`, or `mono`. Full names such as `deuteranopia` also work. |
| `strength`, `strength2` | 0–100. Both default to 85. The second applies only in Dual. |
| `scale` | Dot size in steps of 5. Circles use 50–150, squares use 20–150 or `auto`. A number turns off Auto for squares. |
| `seed` | Integer from 0 to 4294967295. Keep the same shape, density and seed to repeat the layout. |
| `view` | `original`, `simulated`, or `split`. |
| `severity`, `split` | 0–100. Simulation severity defaults to 100. The split divider defaults to 50% from the left. |
| `source` | `text` or `image`. Image files stay local. |
| `method`, `threshold`, `invert` | `binary` or `contour`, 1–99, and `1` or `0`. |
| `overlay`, `position` | Image caption and placement. Use `top`, `center`, or `bottom`. |
| `effect`, `textSize` | `contrast`, `fill`, or `cutout`. Caption size is 20–100 in steps of 5. |
| `palette`, `theme`, `font`, `content-width` | Appearance settings. For example, `palette=paper&theme=light&font=system-sans&content-width=1080`. Use **Preset link** to get the values for any combination. |

## How to interpret the preview

The generator uses linear sRGB projections for deuteranopia and protanopia (Viénot et al.) and tritanopia (Brettel et al.). The matrices come from [DaltonLens](https://github.com/DaltonLens/libDaltonLens/blob/master/svg/cvd_svg_filters.html). Achromatopsia uses a luminance-only approximation. Intermediate severity values blend the original and projected colors.

These are illustrations for experimenting with color. Visibility depends on the viewer and display. Even some people with typical color vision can read hidden figures. [Miyahara, 2009](https://pubmed.ncbi.nlm.nih.gov/19558531/). The generator has no diagnostic use.

The English copy in [en-US.json](./en-US.json) mirrors the strings embedded in the page for offline use.
