# Fonts

## Requirements:
1. Never put a font without unicode-ranges set in front of any with unicode-ranges set.
    - "Base Fonts" do not have unicode-ranges set
2. Add Gentium as the last font except when Gentium Book is the Base Font (to cover any unicode-range holes in other Base Fonts)
    - Gentium is a silent secondary Base Font except when Gentium or Gentium Book are the Base Font. See 4.1.5.
3. If we ever overlap unicode-ranges set in one font with those set in another, then the order among those will also matter.
    - We presently do not have overlap between unicode-ranges set.
4. Multiple places in code examine the classname string, expecting at least part of the string to remain as is now.
    - 4.1. Components that use `adjSelectedFontClass` use `/Pankosmia-AwamiNastaliq(.*)Pankosmia-NotoNastaliqUrdu/gi` when isGraphite is false
      - 4.1.1. When Graphite is not present we replace any set Awami Nastaliq font with Noto Nastaliq Urdu. The RCL method is also using GraphiteTest.jsx but IDK whether it analyzes `adjSelectedFontClass` handling fonts another way. I'd see it helpful to have that written up.
    - Font Settings relies on:
      - 4.1.2. the `/Pankosmia-AwamiNastaliq(.*)Pankosmia-NotoNastaliqUrdu/gi` order
      - 4.1.3. pulling each font's substring from the "font_set" to identify which fonts are set
      - 4.1.4. setting fonts by sending the full font class string consistent with our current set of class names
      - 4.1.5. sets backstop with: `baseFontName.toString().includes("Pankosmia-Gentium") ? baseFontName : ``${baseFontName}, 'Pankosmia-Gentium'``;`


### More on 4.1.1. above:
- Following is how we are determining whether or not Graphite is active. This also catching cases when it is supported but is inactive (turned off):
    - [GraphiteTest.jsx](https://github.com/pankosmia/core-client-workspace/blob/main/src/pages/Workspace/GraphiteTest.jsx) -- `const isGraphite = GraphiteTest();`
- Never display Awami Nastaliq without Graphite. Doing so renders content that does not form words.
  - This also includes Awami Nastaliq Medium, Awami Nastliq Semi Bold, and Awami Nastaliq Extra Bold.


## Current Solution
We've been handling this by using `adjSelectedFontClass`, which uses `isGraphite` from above.
```
  /** adjSelectedFontClass reshapes selectedFontClass if Graphite is absent. */
  const adjSelectedFontClass = isGraphite
  ? typographyRef.current.font_set
  : typographyRef.current.font_set.replace(
    /Pankosmia-AwamiNastaliq(.*)Pankosmia-NotoNastaliqUrdu/gi,
    "Pankosmia-NotoNastaliqUrdu",
    );
```

### Font-Feature-Settings
Font-Feature-Settings are already de-skilled with the exception of one place. They are built into each of our `@font-face {}` definitions in each `panksomia-<Font_Name>.css` file in our webfonts directory, add the panksomia-web server handles updating them there anytime they are changed by a user.

#### Exception
An exception to de-skilled font-feature-settings is in the Font Settings typeable text areas in that they currently apply selection changes directly via inline css to avert race conditions:
- [BlendedFontBaseSelection.jsx](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/BlendedFontBaseSelection.jsx)
- [BlendedFontArabicUrduSelection.jsx](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/)
- [BlendedFontMyanmarSelection.jsx](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/BlendedFontMyanmarSelection.jsx)

## Font Application
We've been applying the following to containers meant to display the user-controlled set of fonts: `className={adjSelectedFontClass}`
- We need to ensure the font class is not overridden in child containers where it is intended.

### Exceptions:

#### Inline Fonts
We have run into a few places where inline fonts have been applied, though have used at least somewhat slightly varying methods.

In the following places we are using inline css for fonts via `style="font-family: ${adjSelectedFontFamiliesStr};"`. If/when this is refactored, then it should also consider Puppeteer PDF Print inline fonts use, which is not outlined here.

Use extra caution to maintain existing PagedJs functionality with both LTR and RTL, with both big books (e.g., Jeremiah and/or Psalm) and small books (e.g., 3 John, 2 John, and/or Philemon) with each. Upon change, re-test all of these scenarios under each active production viewer.

<table style="table-layout: fixed; width: 100%;">
  <tr>
    <th width="150">Comparison</th>
    <th><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx">PreviewText.jsx</a></th>
    <th><a href=">https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx">PdfGenerate.jsx</a></th>
  </tr>
    <tr><td>&nbsp;</td><td>&nbsp;</td><td><em>(PrintPreview would be a better name!)</em></td></tr>
    <tr><td>&nbsp;</td><td><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L46-L52">PreviewText.jsx#L46-L52</a></td><td><a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L93-L105">PdfGenerate.jsx#L93-L105</a></td>
  </tr>
  <tr><td>&nbsp;</td><td>Gets fontFamily from <code>id="fontWrapper"</code></td><td>Gets fontFamily from <code>tempElement</code></td></tr>
  <tr>
    <td>Payload for PagedJS meaningfully reduced by eliminating Eliminating <code>_webfonts.css</code> load.</td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
// Eliminating _webfonts.css pdf load by getting computed font styles.
const [adjSelectedFontFamilies, setAdjSelectedFontFamilies] = useState(null);
useEffect(() => {
  const element = document.getElementById("fontWrapper");
  const computedStyles = window.getComputedStyle(element);
  setAdjSelectedFontFamilies(computedStyles.fontFamily);
}, [adjSelectedFontClass]);
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
// Eliminating _webfonts.css pdf load by getting computed font styles.
// If/when we use adjSelectedFontClass on an element, then reduce to `const computedStyles = window.getComputedStyle(elementRef.current);`
const [adjSelectedFontFamilies, setAdjSelectedFontFamilies] = useState(null);
useEffect(() => {
  const tempElement = document.createElement("div"); // Temporary element with adjSelectedFontClass className
  tempElement.className = adjSelectedFontClass;
  document.body.appendChild(tempElement);
  const computedStyles = window.getComputedStyle(tempElement); // Get font-family from adjSelectedFontClass
  setAdjSelectedFontFamilies(computedStyles.fontFamily);
  document.body.removeChild(tempElement); // Remove temporary element
}, [adjSelectedFontClass]);
</pre></td>
  </tr>
  <tr>
    <td>&nbsp;</td>
    <td>And then in <a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L125-L154">L125-154</a> we:</td>
    <td>And then in <a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L239-L268">L239-L268</a> we:</td>
  </tr>
  <tr>
    <td>In both cases the resulting inline font is <code>style="font-family: ${adjSelectedFontFamiliesStr};"</code><br /><br />And <code>fontUrlFilenames</code> is used later to load fonts.</td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
// Extract names of font css files called by the font class
const parts = adjSelectedFontClass
  .replace("fonts-", "")
  .split("Pankosmia-");
const formatPart = (part) => {
  return part
    .replace(/([a-z])(?=[A-Z])/g, "$1_")
    .replace(/SILSR/g, "SIL_SR"); // Insert underscores between lowercase and uppercase letters and handle SILSR
};
const fontUrlFilenames = parts
  .map((part) => {
    const formattedPart = formatPart(part);
    return formattedPart
      ? `/api/webfonts/pankosmia-${formattedPart}.css`
      : "";
  })
  .filter(Boolean); // Remove empty values
const adjSelectedFontFamiliesStr = adjSelectedFontFamilies.replace(
  /"/g,
  "'",
);
const openPagedPreviewForPdf = async () => {
  const server = window.location.origin;
  const dirAttr = textDir === "rtl" ? ' dir="rtl"' : "";
  const contentHtml = `
          &lt;div id="content"${dirAttr} style="font-family: ${adjSelectedFontFamiliesStr};">
                ${pdfHtml}
          &lt;/div>
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
// Extract names of font css files called by the font class
const parts = adjSelectedFontClass
  .replace("fonts-", "")
  .split("Pankosmia-");
const formatPart = (part) => {
  return part
    .replace(/([a-z])(?=[A-Z])/g, "$1_")
    .replace(/SILSR/g, "SIL_SR"); // Insert underscores between lowercase and uppercase letters and handle SILSR
};
const fontUrlFilenames = parts
  .map((part) => {
    const formattedPart = formatPart(part);
    return formattedPart
      ? `/api/webfonts/pankosmia-${formattedPart}.css`
      : "";
  })
  .filter(Boolean); // Remove empty values
const adjSelectedFontFamiliesStr = adjSelectedFontFamilies.replace(
  /"/g,
  "'",
);
const openPagedPreviewForPdf = async () => {
  const server = window.location.origin;
  const dirAttr = textDir === "rtl" ? ' dir="rtl"' : "";
  const contentHtml = `
          &lt;div id="content"${dirAttr} style="font-family: ${adjSelectedFontFamiliesStr};">
              ${pdfHtml}
          &lt;/div>
</pre></td>
  </tr>
  <tr>
    <td>&nbsp;</td>
    <td>And then in <a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L374-L383">L374-383</a> we:</td>
    <td>And then in <a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L488-L497">L488-L497</a> we:</td>
  </tr>
  <tr>
    <td>Payload for PagedJS meaningfully reduced by eliminating Eliminating <code>_webfonts.css</code> load.</td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const loadStyles = (href) => {
  const link = previewWin.document.createElement("link");
  link.rel = "stylesheet";
  link.href = href;
  previewWin.document.head.appendChild(link);
};
// Load styles
loadStyles(`${server}${cssFile()}`);
fontUrlFilenames.forEach(loadStyles);
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const loadStyles = (href) => {
  const link = previewWin.document.createElement("link");
  link.rel = "stylesheet";
  link.href = href;
  previewWin.document.head.appendChild(link);
};
// Load styles
loadStyles(`${server}${cssFile()}`);
fontUrlFilenames.forEach(loadStyles);
</pre></td>
  </tr>
</table>

#### MUI with adjSelectedFontClass with Awami handled in Font Setting
We are overriding MUI fonts in the Font Settings area so that all Panksomia- provided fonts include styled examples inside the MUI dropdown. It works like this:
1. The displayed font name has `class={adjSelectedFontClass}` [set](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/FontMenuItem.jsx#L27).
2. The font example uses [inline css](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/FontMenuItem.jsx#L39) -- `fontFamily: font.name,`

Unless/until we change the UX/UI experience to de-skill this, we should maintain the above when tackling MUI fonts system-wide. Important parts of this include:
 - Ensure Awami Nastaliq fonts are NOT forced to Noto Nastaliq Urdu under Graphite in any MUI line-height workaround. This section should use the same unaltered `adjSelectedFontClass` as applied throughout to resource and editable content display.
  - While line-height is addressed in a different write-up, there is reason for an additional mention here. In the Arabic/Urdu font display example presented, the character string is a known constant (as long as we don't change it). Thus we were able to work out the necessary Awami height at the current font size with confidence through trial and error. And so we [adjust the MUI line-height in that case](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/FontMenuItem.jsx#L21) -- `const adjHeight = font.name.includes("Awami Nastaliq") ? "1.75" : "";`
  - Note the last bullet includes "at the current font size". If any font size changing implementation impacts this area, then we will need to sort out a special case of adjusting this line-height for each size.
  - Also, if we ever change the character string for the Padauk example then we will want to double-check to confirm it still fits within MUI's default line-height as it currently does. The same goes for any application of font-size adjustment.