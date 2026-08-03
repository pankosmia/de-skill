# Scrolling {WIP}
- This is documented in PR's somewhere, and in code comments. Looking...
  - Caution: There are least two different page layouts to consider.

## Here are two different cases well documented in code comments
The needs documented in core-client-workspace `ConfigureWorkspace.jsx` differ from the needs documented in core-client-content `DataGridComponent.jsx`. Here is restatement of each:

### core-client-workspace `ConfigureWorkspace.jsx`
[L262-L295](https://github.com/pankosmia/core-client-workspace/blob/dev/src/pages/ConfigureWorkspace/ConfigureWorkspace.jsx#L262-L295)
```
  /**
   * Important: These are precise calculations given the state of this component at the time this was set up.
   *              The grid height plus all other elements in the dialog fit inside the PanDialog height.
   *                 This prevents PanDialog from getting an extra, unwanted scrollbar.
   *                    Scrolling is inside the DataGrid with a sticky header.
   *      Wrap beyond the 48px height of the "display options row" is also prevented to avoid unwanted PanDialog scrolling.
   * Reduce inner hight as follows to get the correct DataGrid height:
   * - 64px Less PanDialog's default is `max-height: calc(100% - 64px);` (which corresponds to its surrounding 32px margins default)
   * - 64px Less PanDialog's header
   * - 20px Less Top Padding
   * - 48px Less Display options row
   * - 16px Less Margin
   *      -> Grid is here. In this case the Pagination row is included in the grid height
   * - 20px Less Bottom Padding
   * - 16px Less Bottom Margin
   *  ------
   *   248px This is the minimum amount by which to reduce the innerHeight (const adjustment)
   */
  const adjustment = 300;

  const [maxWindowHeight, setMaxWindowHeight] = useState(
    window.innerHeight - adjustment,
  );

  const handleWindowResize = useCallback(() => {
    setMaxWindowHeight(window.innerHeight - adjustment);
  }, []);

  useEffect(() => {
    window.addEventListener("resize", handleWindowResize);
    return () => {
      window.removeEventListener("resize", handleWindowResize);
    };
  }, [handleWindowResize]);
```

Here is where this is implemented:

[L337-L454](https://github.com/pankosmia/core-client-workspace/blob/dev/src/pages/ConfigureWorkspace/ConfigureWorkspace.jsx#L447-L454)

```
              <Box
                sx={{
                  height: `${maxWindowHeight}px`,
                  display: "flex",
                  flexDirection: "column",
                  width: "100%",
                }}
              >
```

### core-client-content `DataGridComponent.jsx`
[L65-95](https://github.com/pankosmia/core-client-content/blob/dev/src/components/DataGridComponent.jsx#L65-L95)
```
  /**
   * Top 0 puts the top under the margin under the Import / Create buttons.
   * For calculating height we need to adjust for:
   * - 48px minus header
   * - 16px minus margin
   *        -> (App top)
   * - 34px minus Import / Create buttons height
   * - 16px minus margin
   *        -> (this component's top)
   * - 52px minus DataGrid's pagination bar (because it is separate from this component)
   * + 16px plus App's Grid2 bottom margin (so that bottom margin isn't doubled-up)
   * + 16px plus App's outer Box bottom margin (so that bottom margin isn't doubled-up)
   * ======
   * - 134px This is the amount by which to reduce the innerHeight (const adjustment)
   */
  const adjustment = 134;

  const [maxWindowHeight, setMaxWindowHeight] = useState(
    window.innerHeight - adjustment,
  );

  const handleWindowResize = useCallback(() => {
    setMaxWindowHeight(window.innerHeight - adjustment);
  }, []);

  useEffect(() => {
    window.addEventListener("resize", handleWindowResize);
    return () => {
      window.removeEventListener("resize", handleWindowResize);
    };
  }, [handleWindowResize]);
```

And here is where this is implement, with other settings related to scrollbars including width, overflow, and position:

[L3860-L393](https://github.com/pankosmia/core-client-content/blob/dev/src/components/DataGridComponent.jsx#L386-L393)

```
      <Box
        sx={{
          height: `${maxWindowHeight}px`,
          width: "100%",
          overflow: "auto",
          position: "relative",
        }}
      >
```