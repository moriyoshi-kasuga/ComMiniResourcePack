# ComMiniResourcePack

ComMiniPluginのリソースパックです。Minecraft 26.3に対応します。

## 構造

```txt
assets/commini/
├── items/          アイテムの定義。pluginは `item_model` でここを指定する
├── models/item/    形。Blockbenchの出力を置く
└── textures/item/  画像
```

例えば `commini:ss/bullet/iron` は、`items/ss/bullet/iron.json`、`models/item/ss/bullet/iron.json`、`textures/item/ss/bullet/iron.png` の順にたどります。

バニラのファイルは上書きしません。

## 手元で確かめる

このrepoをクライアントの `resourcepacks` に置いて有効にします。ファイルを変えたら、F3+Tで読み直します。

## 配布

`main` にpushすると、GitHub Actionsが新しいReleaseを作り、`ComMiniResourcePack.zip` と `metadata.json` を置きます。

`metadata.json` の項目:

| 項目 | 内容 |
|---|---|
| `commit` | commit hash |
| `title` | commitメッセージの1行目 |
| `committed_at` | commitの日時（ISO 8601） |
| `url` | zipのURL |
| `sha1` | zipのSHA-1 |
