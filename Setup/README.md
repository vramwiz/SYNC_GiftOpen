# SYNC_GiftOpen の配布 ZIP

`make_release_zip.bat` は検証済みの `SYNC_GiftOpen.auf2` を `SYNC_GiftOpen.zip` へ梱包し、同じ AUF2 の XXH3-128 を `SYNC_GiftOpen.catalog.json` に設定します。

## ZIP の作成

既定では `Win64\Release\SYNC_GiftOpen.auf2` を使用します。ハッシュの計算には [xxHash 公式 Windows 版](https://github.com/Cyan4973/xxHash/releases/tag/v0.8.4) の `xxhsum.exe` を使い、`Win64\Dependencies\xxHash-0.8.4` または PATH から探します。

```bat
Setup\make_release_zip.bat
```

AUF2 とハッシュ計算ツールの場所を指定する場合は、`-ReleaseDirectory` と `-XxhsumPath` を渡します。

## ZIP の内容

```text
SYNC_GiftOpen/
  SYNC_GiftOpen.auf2
  README.md
  LICENSE
  COMPONENT_NOTICES.md
```

新しい版を配布する場合は、カタログの `version` 配列の末尾にタグ、公開日、AUF2 の項目を追加してから ZIP を作成します。配布用 README のプレビューは、そのタグの画像を参照します。GitHub リリースには生成した ZIP とカタログ JSON を添付します。
