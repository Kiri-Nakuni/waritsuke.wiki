# waritsuke-svg

確認用の道具。表示リストを SVG に描く。字形は輪郭（パス）にするので、SVG を見る側にフォントは要らない。ライブラリの公開の出力ではない（PDF は [[waritsuke-xdv]] と xdvipdfmx で作る。直接の出力は v0.14.0 で入れる）。

```bash
cargo run -p waritsuke-svg --bin waritsuke-render -- tests/fixtures/sample-tate.tex out
```

ページの領域（`\overlay` の位置の基準）の図は `--regions` で作る：

```bash
cargo run -p waritsuke-svg --bin waritsuke-render -- --regions tests/fixtures/demo-objects-yoko.tex regions.svg
```

ライブラリとしては `page_svg(&layout, &page, &mut outlines)` で一ページを文字列にする。`Outlines` は字形の輪郭のキャッシュで、ページをまたいで使い回す。`regions_svg(&pages)` は領域の図。
