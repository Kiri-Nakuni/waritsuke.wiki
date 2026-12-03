# waritsuke-svg

確認用の道具。表示リストを SVG に描く。字形は輪郭（パス）にするので、SVG を見る側にフォントは要らない。ライブラリの公開の出力ではない（PDF は v0.10.0 で入れる）。

```bash
cargo run -p waritsuke-svg --bin waritsuke-render -- tests/fixtures/sample-tate.tex out
```

ライブラリとしては `page_svg(&layout, &page, &mut outlines)` で一ページを文字列にする。`Outlines` は字形の輪郭のキャッシュで、ページをまたいで使い回す。
