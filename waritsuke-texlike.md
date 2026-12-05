# waritsuke-texlike

テスト用の記法の解析器。原稿は、先頭のフロントマター（文書の設定）と、LaTeX 風の命令を使う本文からなる。記法の全体は [docs/texlike.md](https://github.com/Kiri-Nakuni/waritsuke/blob/main/docs/texlike.md)。

```text
---
direction = tate
fontsize = 13Q
chars = 40
baselineskip = 22H
mode = unpaged
jafont = "fonts/ja.otf"
font = "TeX Gyre Termes"
fallback = "Noto Sans Symbols 2"
---
\ruby{山茶花}{さざんか}の\ruby{苗木}{なえ|ぎ}。
```

## 使い方

```rust
let fonts = waritsuke_texlike::SystemFonts::new();
let doc = waritsuke_texlike::parse(&source)?          // Manuscript（設定と本文。フォントはまだ読まない）
    .into_document(|f| fonts.load(f, base))?;       // フォントを読んで Document にする
```

- フォントの指定（`FontSpec`）はパスか名前。名前はシステムのフォント（fontdb）から探す。パスは `base`（原稿のフォルダ）からの相対。
- `into_document` はフォントを読む関数を受け取るので、読み方（キャッシュ、埋め込みのフォント）は呼ぶ側で決められる。
- 解析の誤りは `Vec<ParseError>` で、位置を持つ。
- システムのフォントの一覧は、一度作るとファイルに書いて次から読める（`SystemFonts::write_index`・`read_index`。
  フォントのフォルダとファイルの更新時刻が変わっていれば読まない）。`clear` で捨てる。
- 文書の言語（`lang`）は組版に使わないので core に渡さず、`Manuscript::lang()` で読む。

機能ごとの見本の原稿は [tests/fixtures](https://github.com/Kiri-Nakuni/waritsuke/blob/main/tests/fixtures/README.md)。
