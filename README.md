# Ishihara Studio

**[Open Ishihara Studio on GitHub Pages](https://slyke.github.io/Ishihara-Studio/)**

Create round or square Ishihara-style plates from text and images, compare color vision simulations, and export PNG or SVG.

To use the generator offline, download [index.html](./index.html) and open it in a modern browser. The file includes its own CSS, JavaScript and icons. It needs no npm packages, build step or backend.

## Create a plate

1. Choose **Circle** for up to eight characters or **Square** for up to 144 characters with line breaks. Squares automatically fit the dots to the message. Move **Dot size** to override Auto, down to 20%.
2. Choose **Text** or **Image**. For an image, use **Black & white** for filled shapes or **Contours** for outlines. Adjust the threshold and check the thumbnail. Images stay in your browser.
3. To add lettering to an image, type in **Add text**. Choose the placement and size. **Contrast** swaps the pattern and background under the letters. **Fill** draws them into the pattern. **Cut out** removes them.
4. Pick a vision type and mode. **Standard** aims to hide the pattern from the selected vision type. **Reverse** uses color variation to camouflage a subtler pattern that becomes clearer in the simulation. Adjust **Pattern strength** to change the plate.
5. Choose **Simulated** or drag the divider in **Split**. The **Severity** slider affects only the preview. Use **Shuffle** for a new arrangement or expand the preview to hide the answer.
6. Export a 2048 × 2048 PNG or an SVG of editable circles. Both save the original colors and the current preview background. For a white background, choose the D4rk theme and Light mode under **Appearance**.

## How to interpret the preview

The generator uses linear sRGB projections for deuteranopia and protanopia (Viénot et al.) and tritanopia (Brettel et al.). The matrices come from [DaltonLens](https://github.com/DaltonLens/libDaltonLens/blob/master/svg/cvd_svg_filters.html). Achromatopsia uses a luminance-only approximation. Intermediate severity values blend the original and projected colors.

These are illustrations for experimenting with color. Visibility depends on the viewer and display. Even some people with typical color vision can read hidden figures. [Miyahara, 2009](https://pubmed.ncbi.nlm.nih.gov/19558531/). The generator has no diagnostic use.

The English copy in [en-US.json](./en-US.json) mirrors the strings embedded in the page for offline use.
