# elecxzy Cute Theme

日本語 | [English](README.en.md)

淡いピンクの、かわいいライトテーマです。テキストエディタ [elecxzy](https://github.com/kurouna/elecxzy) の配色「Cute」を Chrome に移しました。

![新しいタブ](store/screenshot-newtab.png)

![ページの表示](store/screenshot-page.png)

## 配色

| elecxzy の色 | 値 | Chrome で使う場所 |
|---|---|---|
| `titleBarBackground` | `#FFECF2` | ウィンドウの枠 |
| `titleBarForeground` | `#5C4A5A` | 選んでいないタブの文字 (非アクティブなウィンドウでは不透明度 90%) |
| `editorBackground` | `#FFF5F8` | 選んでいるタブ、ツールバー、新しいタブの背景 |
| `editorForeground` | `#5C4A5A` | タブ、ブックマーク、ツールバーの文字とアイコン |
| `editorSelection` | `#FFD1E1` | 選んでいないタブ |
| `minibufferBackground` | `#FFECF2` | アドレスバー (入力中) |
| `minibufferForeground` | `#5C4A5A` | アドレスバーの文字 |
| `modelineBackground` / `modelineForeground` | `#FFA6C9` / `#FFFFFF` | 使いません (アイコンにだけ使っています) |
| `scrollbarForeground` | `#FFA6C9` | 使いません (Chrome のテーマでは変えられません) |

## Chrome の制約

- 入力中でないアドレスバーの色は、Chrome がツールバーの色から自動で決めます (Chrome 159 では `#E0D8DB`)。
- シークレットウィンドウには反映されません。
- ウェブページの中の色は変わりません。
- 新しいタブの Google のロゴとショートカットの丸は、Chrome が背景の色に合わせて自動でピンクにします。

## 手元で試す

1. `chrome://extensions` を開き、「デベロッパー モード」をオンにします。
2. 「パッケージ化されていない拡張機能を読み込む」で `theme` フォルダを選びます (Chrome が `theme` に `Cached Theme.pak` を書き込みますが、Git と zip には入りません)。

元に戻すには、`chrome://settings/appearance` でテーマをリセットします。

## ストアに出す zip を作る

`theme/manifest.json` の `version` を上げてから、このフォルダで実行します (ファイル名の版も合わせます)。

```powershell
New-Item -ItemType Directory -Force dist | Out-Null; Compress-Archive -Path theme\manifest.json, theme\icons, theme\_locales -DestinationPath dist\elecxzy-cute-theme-1.0.0.zip -Force
```

ストアに入力する文章と画像は [store/LISTING.md](store/LISTING.md) にあります。

## ライセンス

[MIT](LICENSE)
