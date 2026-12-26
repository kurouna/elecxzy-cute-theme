# elecxzy Cute Theme

[日本語](README.md) | English

A cute, soft pink light theme, bringing the "Cute" colors of the [elecxzy](https://github.com/kurouna/elecxzy) text editor to Chrome.

![New Tab page](store/screenshot-newtab.png)

![Browsing a page](store/screenshot-page.png)

## Colors

| elecxzy color | Value | Used in Chrome for |
|---|---|---|
| `titleBarBackground` | `#FFECF2` | Window frame |
| `titleBarForeground` | `#5C4A5A` | Background tab text (90% opacity in inactive windows) |
| `editorBackground` | `#FFF5F8` | Active tab, toolbar, New Tab page background |
| `editorForeground` | `#5C4A5A` | Tab, bookmark and toolbar text and icons |
| `editorSelection` | `#FFD1E1` | Background tabs |
| `minibufferBackground` | `#FFECF2` | Address bar (while typing) |
| `minibufferForeground` | `#5C4A5A` | Address bar text |
| `modelineBackground` / `modelineForeground` | `#FFA6C9` / `#FFFFFF` | Not used (only in the icon) |
| `scrollbarForeground` | `#FFA6C9` | Not used (Chrome themes cannot change it) |

## Chrome limitations

- When you are not typing in it, Chrome picks the address bar color from the toolbar color (`#E0D8DB` in Chrome 159).
- The theme does not apply to Incognito windows.
- Colors inside web pages do not change.
- On the New Tab page, Chrome turns the Google logo and the shortcut circles pink on its own to match the background.

## Try it locally

1. Open `chrome://extensions` and turn on Developer mode.
2. Click "Load unpacked" and choose the `theme` folder. (Chrome writes `Cached Theme.pak` into it; Git and the zip leave it out.)

To go back, reset the theme in `chrome://settings/appearance`.

## Build the zip for the store

Raise `version` in `theme/manifest.json`, then run this in this folder (update the version in the file name too).

```powershell
New-Item -ItemType Directory -Force dist | Out-Null; Compress-Archive -Path theme\manifest.json, theme\icons, theme\_locales -DestinationPath dist\elecxzy-cute-theme-1.0.0.zip -Force
```

Store listing text and images are in [store/LISTING.md](store/LISTING.md).

## License

[MIT](LICENSE)
