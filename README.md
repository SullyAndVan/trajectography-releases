<p align="center">
  <img src="docs/images/app-icon.png" width="76" height="76" alt="Trajectography origami boat icon">
</p>

<h1 align="center">Trajectography</h1>

<p align="center"><strong>Your journeys, mapped.</strong></p>

<p align="center">A location-aware 5K wallpaper and a personal atlas for your Mac.</p>

<p align="center">
  <a href="#macos-setup">Install on macOS</a>&emsp;
  <a href="#your-trajectography">Trajectography</a>&emsp;
  <a href="#wallpaper-studio">Wallpaper Studio</a>&emsp;
  <a href="https://buymeacoffee.com/sullyandvan">Support</a>
</p>

![The Midnight wallpaper with Apple widgets arranged on both sides of the macOS desktop](docs/images/desktop.webp)

*Desktop preview in Midnight.* [Apple widget reference](https://www.apple.com/newsroom/2023/06/macos-sonoma-brings-new-capabilities-for-elevating-productivity-and-creativity/)

## Your Trajectography

When Trajectography applies a wallpaper, it saves the area that wallpaper covered. As you use wallpapers in more places, those areas appear as colored patches in your private map. The color blends smoothly where patches overlap, and streets and buildings come into view inside them.

![Trajectography showing three saved wallpaper areas, two of them overlapping](docs/images/visit-map.webp)

*Three example wallpaper locations shown in the Linen palette. The dot marks the current location.*

- Drag to pan. Scroll or pinch to move between the globe and street level.
- Pick **Auto**, **Flat Map**, or **Globe**. Use **My Location** or **Last Location** to recenter.
- Each highlight stays anchored to the area shown in the wallpaper preview. Earlier records without a saved zoom use 14.6.

## macOS setup

**Requires macOS 14 or later.** The same disk image supports Apple silicon and Intel Macs.

1. [Download Trajectography 1.7.1](https://github.com/SullyAndVan/trajectography-releases/releases/download/v1.7.1/Trajectography-1.7.1.dmg).
2. Open the disk image and drag **Trajectography** into **Applications**.
3. Open Trajectography from **Applications**. If macOS blocks this preview because it has not been notarized, go to **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. [Apple's first-launch instructions](https://support.apple.com/en-us/102445)
4. Select **Create Trajectography** and allow location access when macOS asks. Turn on **Automatic Wallpaper** in Wallpaper Studio to have the wallpaper follow your location.

The release includes `SHA256SUMS.txt` for checking the download.

## Wallpaper Studio

Use **Theme Preset** or edit the six map colors, then use the preview to set the framing. While recording, the preview follows your location. Choose **4K (3840 × 2160)**, **5K (5120 × 2880)**, **6K (6016 × 3384)**, or **8K (7680 × 4320)** under **Resolution**. All presets preserve the same 16:9 framing. The Resolution menu marks the smallest preset that covers the current display.

![Wallpaper Studio showing a wallpaper preview alongside the resolution menu and color controls](docs/images/wallpaper-studio.webp)

- Turn **Building outlines** on to show the footprints available at your chosen scale.
- Pick **Crossfade**, **Slide**, or **Instant** for wallpaper changes. The app uses Instant when macOS Reduce Motion is enabled.
- Use **Apply** to save the settings. With **Automatic Wallpaper** enabled, the app updates the main display after moving at least 2 km, with a 15-minute interval between automatic updates. **Refresh Wallpaper** requests an immediate update.

### Wallpaper palettes

<table>
  <tbody>
    <tr>
      <td width="50%">
        <a href="docs/images/palette-han-night.webp"><img src="docs/images/palette-han-night.webp" width="720" alt="Desktop preview with the Midnight preset"></a><br>
        <strong>Midnight</strong>
      </td>
      <td width="50%">
        <a href="docs/images/palette-linen.webp"><img src="docs/images/palette-linen.webp" width="720" alt="Desktop preview with the Linen preset"></a><br>
        <strong>Linen</strong>
      </td>
    </tr>
    <tr>
      <td width="50%">
        <a href="docs/images/palette-pine.webp"><img src="docs/images/palette-pine.webp" width="720" alt="Desktop preview with the Pine preset"></a><br>
        <strong>Pine</strong>
      </td>
      <td width="50%">
        <a href="docs/images/palette-rose-dusk.webp"><img src="docs/images/palette-rose-dusk.webp" width="720" alt="Desktop preview with the Rose Dusk preset"></a><br>
        <strong>Rose Dusk</strong>
      </td>
    </tr>
    <tr>
      <td width="50%">
        <a href="docs/images/palette-paper-ink.webp"><img src="docs/images/palette-paper-ink.webp" width="720" alt="Desktop preview with the Ink &amp; Paper preset"></a><br>
        <strong>Ink &amp; Paper</strong>
      </td>
      <td width="50%">
        <a href="docs/images/palette-tideline.webp"><img src="docs/images/palette-tideline.webp" width="720" alt="Desktop preview with the Tideline preset"></a><br>
        <strong>Tideline</strong>
      </td>
    </tr>
  </tbody>
</table>

## Menu bar and location

Use **Create Trajectography** to allow location access. Recording continues while Trajectography runs. Visit stamps and sampled locations stay in `~/Library/Application Support/MapWallpaper/`. The app starts a new recording segment after a restart or a gap of more than ten minutes between reliable fixes.

Enable **Open at Login** from the menu bar to start Trajectography when you sign in to macOS. If approval is pending, select **Review Login Items…**.

## Visit data

Open **Data** from the app or menu bar. **Export Trajectography** saves your wallpaper areas to a JSON file. **Import Trajectography** merges areas from a backup without replacing your existing map.

Choose **Data → Connect Google Drive** to open Google sign-in. Google OAuth verification is pending and Google may limit access to test accounts. Local visit tracking, wallpaper generation, import, and export are available in this release.

## Map data

Maps use [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) and tiles from [OpenFreeMap](https://openfreemap.org/) with data from [OpenStreetMap](https://www.openstreetmap.org/copyright) and [OpenMapTiles](https://openmaptiles.org/). City search uses the [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) with GeoNames data.
