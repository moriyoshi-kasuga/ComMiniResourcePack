# ComMiniResourcePack

ComMiniPluginのリソースパックです。Minecraft 26.3に対応します。

## 構造

```txt
assets/commini/
├── items/          アイテムの定義。pluginは `item_model` でここを指定する
├── models/item/    形。Blockbenchの出力を置く
└── textures/item/  画像
```

例えば `commini:ss_bullet/iron` は、`items/ss_bullet/iron.json`、`models/item/ss_bullet/iron.json`、`textures/item/ss_bullet/iron.png` の順にたどります。

バニラのファイルは上書きしません。

## 手元で確かめる

このrepoをクライアントの `resourcepacks` に置いて有効にします。ファイルを変えたら、F3+Tで読み直します。

## 配布

`main` にpushすると、GitHub Actionsが新しいReleaseを作り、`ComMiniResourcePack.zip` と `metadata.json` を置きます。

最新の `metadata.json` は `https://github.com/moriyoshi-kasuga/ComMiniResourcePack/releases/latest/download/metadata.json` で取れます。中にzipのURLとSHA-1があります。
