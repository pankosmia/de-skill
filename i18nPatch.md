# i18nPatch.json / `branding.software.name.en`
Our current approach assumes a developer never removes the `branding.software.name.en` key. While not completely de-skilled, perhaps this is a safe enough assumption (?), though the developer may or may not figure out that the value will come from `app_config.env` (for a single source of truth) no matter what they change it to in this file?

<table style="table-layout: fixed; width: 100%;">
  <tr>
    <th>Linux</th><th>MacOS</th><th>Windows</th>
  </tr>
  <tr>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/linux/scripts/app_setup.bsh#L24">app_setup.bsh#L24</a></td>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/macos/scripts/app_setup.zsh#L24">app_setup.zsh#L24</a></td>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/windows/scripts/app_setup.bat#L26">app_setup.bat#L26</a></td>
  </tr>
  <tr>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">`name="../../globalBuildResources/i18nPatch.json"`</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">`name="../../globalBuildResources/i18nPatch.json"`</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">set "name=..\..\globalBuildResources\i18nPatch.json"</pre></td>
  </tr>
  <tr>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/linux/scripts/app_setup.bsh#L39-L51">app_setup.bsh#L39-L51:</a></td><td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;"><a href="https://github.com/pankosmia/desktop-app-template/blob/main/linux/scripts/app_setup.zsh#L39-L51">app_setup.zsh#L39-L51</a></pre></td><td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;"><a href="https://github.com/pankosmia/desktop-app-template/blob/main/windows/scripts/app_setup.bat#L41-L45">app_setup.bat#L41-L45</a></pre></td>
  </tr>
  <tr>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
  # File exists — update only branding.software.name.en,
  # restoring the key path if any part of it is missing
  node -e "
    const fs = require('fs');
    const data = JSON.parse(fs.readFileSync('$name', 'utf8'));

    if (!data.branding) data.branding = {};
    if (!data.branding.software) data.branding.software = {};
    if (!data.branding.software.name) data.branding.software.name = {};
    data.branding.software.name.en = '$APP_NAME';

    fs.writeFileSync('$name', JSON.stringify(data, null, 2) + '\n');
  "
</pre></td>
  <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
  # File exists — update only branding.software.name.en,
  # restoring the key path if any part of it is missing
  node -e "
    const fs = require('fs');
    const data = JSON.parse(fs.readFileSync('$name', 'utf8'));

    if (!data.branding) data.branding = {};
    if (!data.branding.software) data.branding.software = {};
    if (!data.branding.software.name) data.branding.software.name = {};
    data.branding.software.name.en = '$APP_NAME';

    fs.writeFileSync('$name', JSON.stringify(data, null, 2) + '\n');
  "
</pre></td>
  <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
  REM File exists — update only branding.software.name.en,
  REM restoring the key path if any part of it is missing; Keep `node -e` on a single line for cmd.exe!
  setlocal DISABLEDELAYEDEXPANSION
  node -e "const fs = require('fs'); const p = process.argv[1]; const data = JSON.parse(fs.readFileSync(p, 'utf8')); if (!data.branding) data.branding = {}; if (!data.branding.software) data.branding.software = {}; if (!data.branding.software.name) data.branding.software.name = {}; data.branding.software.name.en = process.argv[2]; fs.writeFileSync(p, JSON.stringify(data, null, 2) + '\n');" "%nameFwd%" "%APP_NAME:'=%"
  endlocal
</pre></td>
  </tr>
</table>
