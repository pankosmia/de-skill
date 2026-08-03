# Line Height
We have run into line-height issues multiple times with two different fonts -- Padauk and Awami Nastaliq. While this Padauk is less sensitive that Awami Nastaliq, we have still managed to overdue line constrains and cause vertical line overlap in Padauk.

The challenge with fixed line heights in both cases how much line height is required varies not only by which characters are involved, but also on the sequence of characters involved.

While the line-height requirements of Padauk are not as extreme as that of Awami Nastaliq, we have still managed to cause vertical overlap in Padauk in multiple instances where fixed line heights have managed to work their way into our resulting code one way or another.

Every font comes with line height that adjusts accurately to its needs at each given font size. The best outcome with both Padauk and Awami Nastaliq is always going to be to implement responsive line-height design by letting the font itself determine the line-height as it accounts for the full scope of possibilities.

In our current instances where tailwind has been injecting unwanted line-height, we have been overriding this with `style={{ ...style, lineHeight: "normal" }}` in core-client-workspace:
- WorkspaceCard.jsx
- WorkspaceCruncherCard.jsx

## MUI LineHeight adjust for fixed Awami Nastaliq text
In the Arabic/Urdu font display example presented in MUI in Font Settings, the character string is a known constant (as long as we don't change it). Thus we were able to work out the necessary Awami height *at the current font size* with confidence through trial and error. And so we [adjust the MUI line-height in that case](https://github.com/pankosmia/core-client-settings/blob/dev/src/components/FontMenuItem.jsx#L21) -- `const adjHeight = font.name.includes("Awami Nastaliq") ? "1.75" : "";`
  - Note the last bullet includes "at the current font size". If any font size changing implementation impacts this area, then we will need to sort out a special case of adjusting this line-height for each size.
  - Also, if we ever change the character string for the Padauk example then we will want to double-check to confirm it still fits within MUI's default line-height as it currently does. The same goes for any application of font-size adjustment.
