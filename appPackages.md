# `desktop-app-*` package / package change nuance

`desktop-app-*` repos are currently factored into built apps manually via copy command, not by way of a package manager.  While changes made to `package.json` and/or the lock file will be realized in a development environment, neither those changes nor any dependencies will be included in installation file builds unless added manually by operating system.

If we do make app-impacting changes to `package.json` or its lock file that do impact the installed app, and we do not make corresponding changes above, then the symptom will be a os-specific error that stops the app from working.  OS-by-os the module indicated in the error for that OS should be addresses, and then a new installation (or simulated installation) needs to be run to see whether not a dependency also needs to be addressed. This process should continue until there are no errors in the installation package for any OS.

## Where else packages may need to be changed or added (if needed by the app):
<table style="table-layout: fixed; width: 100%;">
  <tr>
    <th>Linux</th><th>MacOS</th><th>Windows</th>
  </tr>
  <tr>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/linux/install/makeInstallElectronite.bsh#L103-L150">makeInstallElectronite.bsh#L103-L150</a></td>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/macos/install/makeInstallElectronite.sh#L111-L139">makeInstallElectronite.sh#L111-L139</a></td>
    <td><a href="https://github.com/pankosmia/desktop-app-template/blob/main/windows/install/makeInstallElectronite.ps1#L164-L190">makeInstallElectronite.ps1#L164-L190</a></td>
  </tr>
  <tr>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
# Copy required node_modules and dependencies -- all OSes
NODE_MODULES_SRC="../../node_modules"
NODE_MODULES_DEST="${APP_BASE_DIR}/electron/node_modules"
ALL_OS_MODULES=(
    "puppeteer-core"
    "@puppeteer/browsers"
    "chromium-bidi"
    "debug"
    "devtools-protocol"
    "ms"
    "typed-query-selector"
    "webdriver-bidi-protocol"
    "ws"
    "semver"
    "proxy-agent"
    "lru-cache"
    "agent-base"
    "proxy-from-env"
    "progress"
    "mitt"
)
for mod in "${ALL_OS_MODULES[@]}"; do
    mkdir -p "${NODE_MODULES_DEST}/${mod}"
    cp -R "${NODE_MODULES_SRC}/${mod}/." "${NODE_MODULES_DEST}/${mod}/"
done
LINUX_MODULES=(
    "tar-fs"
    "tar-stream"
    "streamx"
    "events-universal"
    "fast-fifo"
    "text-decoder"
    "b4a"
    "pump"
    "once"
    "wrappy"
    "end-of-stream"
)
for mod in "${LINUX_MODULES[@]}"; do
    mkdir -p "${NODE_MODULES_DEST}/${mod}"
    cp -R "${NODE_MODULES_SRC}/${mod}/." "${NODE_MODULES_DEST}/${mod}/"
done
echo "Successfully copied node_modules dependencies"
    </pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
# Copy required node_modules and dependencies -- all OSes
NODE_MODULES_SRC="../../node_modules"
NODE_MODULES_DEST="${APP_BASE_DIR}/Contents/electron/node_modules"
ALL_OS_MODULES=(
    "puppeteer-core"
    "@puppeteer/browsers"
    "chromium-bidi"
    "debug"
    "devtools-protocol"
    "ms"
    "typed-query-selector"
    "webdriver-bidi-protocol"
    "ws"
    "semver"
    "proxy-agent"
    "lru-cache"
    "agent-base"
    "proxy-from-env"
    "progress"
    "mitt"
)
for mod in "${ALL_OS_MODULES[@]}"; do
    mkdir -p "${NODE_MODULES_DEST}/${mod}"
    cp -R "${NODE_MODULES_SRC}/${mod}/." "${NODE_MODULES_DEST}/${mod}/"
done
echo "Successfully copied node_modules dependencies"
</pre></td>
    <td style="border: 1px solid #ccc; padding: 4px 8px; vertical-align: top; overflow: hidden;"><pre style="margin: 0; white-space: pre;">
# Copy required modules and dependencies -- all OSes
$allOsModules = @(
    "puppeteer-core",
    "@puppeteer\browsers",
    "chromium-bidi",
    "debug",
    "devtools-protocol",
    "ms",
    "typed-query-selector",
    "webdriver-bidi-protocol",
    "ws"
    "semver"
    "proxy-agent"
    "lru-cache"
    "agent-base"
    "proxy-from-env"
    "progress"
    "mitt"
)
foreach ($mod in $allOsModules) {
    $modDest = Join-Path $nodeModulesDest $mod
    New-Item -ItemType Directory -Path $modDest -Force | Out-Null
    Copy-Item -Path (Join-Path $nodeModulesSrc "$mod\*") -Destination $modDest -Recurse -Force -ErrorAction Stop
}
Write-Host "Successfully copied node_modules dependencies"
</pre></td>
  </tr>
</table>
