# Script Direction
If a burrito states its direction then that is used, otherwise we determine the direction by analyzing all characters in the text to be displayed.

## Example using BcvArticlesViewerMuncher.jsx
### If the burrito states direction then use it as the otherwise calculable direction: -- [L32-L36](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/BcvArticles/BcvArticlesViewerMuncher.jsx#L32-L36)
```
const [textDir, setTextDir] = useState(
  metadata?.script_direction
    ? metadata.script_direction.toLowerCase()
    : undefined,
);
```

### Put burrito direction in a different variable if it exists - [L44-47](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/BcvArticles/BcvArticlesViewerMuncher.jsx#L44-L47)

```
const sbScriptDir = metadata?.script_direction
  ? metadata.script_direction.toLowerCase()
  : undefined;
const sbScriptDirSet = sbScriptDir === "ltr" || sbScriptDir === "rtl";
```

### Only calculate direction if burrito direction does not exist -- [L137-L139](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/BcvArticles/BcvArticlesViewerMuncher.jsx#L137-L139)
```
if (!sbScriptDirSet) {
  const dir = await TextDir(ret.toString(), "md");
  setTextDir(dir);
}
```

### Determining Direction
[TextDir](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/helpers/TextDir.jsx) currently needs to be told what type of content is to be analyzing for direction so it knows what type of LTR markup to consider, if any. The BcvArticlesViewerMuncher example above is markdown, so it sends the "md" prop to TextDir. Other [types of text handled](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/helpers/TextDir.jsx#L82-L96) in addition to md include html, usfm, text (with no markup), and unspecified. The top of [TextDir.jsxL3-L30](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/helpers/TextDir.jsx#L3-L30) has a few pertinent comments on each type.
- De-Skill idea: We could write an automatic text-type identifier to distinguish between these types of text. (We have been caught at least once when they type of content was changed without this test being changed, and we had to notice the issue and correct it later.)
  - There would be outlier cases that may not be able to be automatically identified, but the ones below would not fit real-world burrito use:
    - HTML or Markdown content containing usfm examples.
    - Text content containing usfm, md and/or html examples.

### Applying Direction
#### React Renders

Text direction is applied to the container displaying the text via `dir={!sbScriptDirSet ? textDir : undefined}`. In [BcvArticlesViewerMuncher.jsx#L172](https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/BcvArticles/BcvArticlesViewerMuncher.jsx#L172) this is implemented as `<Box sx={{ flexGrow: 1 }} dir={!sbScriptDirSet ? textDir : undefined}>`.

#### PagedJS
Direction is applied in PDF View and Print Preview ("Export to PDF") after `const textDir = await TextDir(pdfHtml, "html");` as follows (same in both):
<table style="table-layout: fixed; width: 100%;">
  <tr>
    <th><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx">PreviewText.jsx</a></th>
    <th><a href=">https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx">PdfGenerate.jsx</a></th>
  </tr>
    <tr><td>&nbsp;</td><td><em>(PrintPreview would be a better name!)</em></td></tr>
    <tr><td><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L150-L154">PreviewText.jsx#L150-L154</a></td><td><a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L264-L268">PdfGenerate.jsx#L264-L268</a></td>
  </tr>
  <tr>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const dirAttr = textDir === "rtl" ? ' dir="rtl"' : "";
const contentHtml = `
        &lt;div id="content"${dirAttr} style="font-family: ${adjSelectedFontFamiliesStr};">
            ${pdfHtml}
        &lt;/div>
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const dirAttr = textDir === "rtl" ? ' dir="rtl"' : "";
const contentHtml = `
        &lt;div id="content"${dirAttr} style="font-family: ${adjSelectedFontFamiliesStr};">
            ${pdfHtml}
        &lt;/div>
</pre></td>
  </tr>
</table>

#### Text Direction and CSS Style Sheets
Where styles are text-direction specific, we've been setting up separate mirrored stylesheets with one for LTR and one for RTL. These are applied in PDF View and Print Preview ("Export to PDF") after `const textDir = await TextDir(pdfHtml, "html");` as follows (same in both):
<table style="table-layout: fixed; width: 100%;">
  <tr>
    <th><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx">PreviewText.jsx</a></th>
    <th><a href=">https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx">PdfGenerate.jsx</a></th>
  </tr>
    <tr><td>&nbsp;</td><td><em>(PrintPreview would be a better name!)</em></td></tr>
    <tr><td><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L113-L123">PreviewText.jsx#L113-L123</a></td><td><a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L227-L237">PdfGenerate.jsx#L227-L237</a></td>
  </tr>
  <tr>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const cssFile = () => {
  if (pdfType === "para") {
    return textDir === "ltr"
      ? "/api/app-resources/pdf/para_bible_page_styles.css"
      : "/api/app-resources/pdf/para_bible_page_styles_rtl.css";
  } else {
    return textDir === "ltr"
      ? "/api/app-resources/pdf/bcv_bible_page_styles.css"
      : "/api/app-resources/pdf/bcv_bible_page_styles_rtl.css";
  }
};
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
const cssFile = () => {
  if (pdfType === "para") {
    return textDir === "ltr"
      ? "/api/app-resources/pdf/para_bible_page_styles.css"
      : "/api/app-resources/pdf/para_bible_page_styles_rtl.css";
  } else {
    return textDir === "ltr"
      ? "/api/app-resources/pdf/bcv_bible_page_styles.css"
      : "/api/app-resources/pdf/bcv_bible_page_styles_rtl.css";
  }
};
</pre></td>
  </tr>
    <tr><td><a href="https://github.com/pankosmia/core-client-workspace/blob/dev/src/munchers/TextTranslation/SimplifiedEditor/components/PreviewText.jsx#L374-L383">PreviewText.jsx#374-L383</a></td><td><a href="https://github.com/pankosmia/core-contenthandler_text_translation/blob/dev/src/pages/Export/PdfGenerate.jsx#L488-L497">PdfGenerate.jsx#L488-L497</a></td>
  </tr>
  <tr>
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

### Add editable direction to burrito creation?
We've demonstrated a working solution without this except for the following two cases:
- **A UX Change:**  Right now we start all empty editing panes in LTR. It then switches to RTL when RTL characters are typed. The works, though our ergonomics expert should determine.
- **Address an Edge Case:** For some odd reason a mixed direction content owner decides the want the document to take the minority direction instead of the majority direction.  Said differently, the owner want to override our scientific calculations with the artistic method of their choice.

If added for the sake of either of these cases, at the same time also include ability to change dir in the burrito through the UI after it has been set. Otherwise wait until it will also be made editable before it is added.

#### Unicode 17
Font-Detect-RHL should assess additions from Unicode 16 to 17 with respect to any RTL additions in particular, if any.

## Script Direction and Overall App Layout
- It is not possible to accurately determine script direction from language code in all cases because some languages have multiple writing styles in different directions (e.g., Uyghur, Azeri, Serbo-Croatian, Kurdish (Sorani), Punjabi, Kyrgyz, Turkmen, Javanese, Malay, ...)
- However, we can already access the direction of i18n entries for any entered language with our existing `TextDir` component.
