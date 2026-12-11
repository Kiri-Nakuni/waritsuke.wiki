# waritsuke-core

組版の本体。Qt にも原稿の記法にも依存せず、入出力もしない。結果は `Document` と、渡した飾りのコールバックだけで決まる。

## 基本の流れ

```rust
use waritsuke_core::{Engine, Mode};

let mut engine = Engine::new(); // 使い回すと、変わらなかった段落の結果を再利用する
let layout = engine.layout(&doc, Mode::Preview { focus: None });
for page in &layout.pages {
    for item in page.all_items() { /* 字形の並びと罫 */ }
}
for d in &layout.diagnostics { eprintln!("{:?}: {}", d.kind, d.message); }
```

- `Mode::Preview { focus }`：`focus` の段落（カーソルのある段落）は貪欲法、ほかは段落全体の最適化で行分割する。
- 差分組版：同じ `Engine` で組み直すと、編集された段落だけを組み直す。結果は全体を組み直したときと一致する。

## 文書（`Document`）

`Document { settings, blocks }`。

- ブロック：`Block::Paragraph`・`Heading`（別行・同行・窓見出し `HeadingForm`、副題）・`Quote`（別行の引用）・
  `PageBreak`（改ページ・改丁・改段）・`TitlePage`（扉）・`Object`（ブロックの外部オブジェクト）・`Overlay`・
  `OverlayEnd`（重ねて描くもの）・`Table`（表）・`Code`（コードブロック）・`Separator`（区切り）・`Contents`（目次）・
  `Index`（索引）など。引用 `Quote` はブロックを入れ子にでき、囲み（`Frame`）を付けられる。
- インライン：`InlineKind::Text`・`Ruby`・`TateChuYoko`・`Warichu`・`Emphasis`・`Jidori`・`Scripted`（添え字）・
  `Furiwake`（振分け）・`Note`（注）・`Object`（インラインの外部オブジェクト）・`Kern`・`Space`・`LineBreak`。
- 段落の設定は `Paragraph::style`、字の書体は `Inline::style`（`InlineStyle`）。

## 目次と索引

`Block::Contents` と `Block::Index` は、組む前に、文書の見出しと索引の項目（`InlineKind::IndexEntry`）からブロックに
置き換わる。ページ番号は組んだ結果から決めて組み直す。作り方は `Engine::set_generate` に渡す `Generate` で差し替え
られる（目次は `ContentsEntry`、索引は `IndexItem` の並びを受け取り、ブロックを返す）。既定の作り方
（`default_contents`・`default_index`）と、読みの比べ方 `index_order`・まとまり `index_group` は公開してあるので、
差し替える側から一部だけ使える。

## 設定（`Settings`）

- 組方向、字の大きさ、字詰め、行送り（`PageSpec`）。
- ページ：`PageMode::Unpaged`（ページなし）か `PageMode::Paged`（紙、行数、天・ノドの余白、ノンブル `Pagination`、段組 `Columns`）。
- フォント：`FontSet`（和文・欧文と、字の範囲を指定した上書き `overrides`、字形がないときの代替 `fallback`）。フォントはバイト列（`FontData`）で渡す。名前から探すのは [[waritsuke-texlike]] の役目。
- JLReq の別の方法の選択：`Rules`（[LIMITATIONS §4](https://github.com/Kiri-Nakuni/waritsuke/blob/main/LIMITATIONS.md)）。

## 外部オブジェクトと重ねて描くもの

core は画像などの中身を知らない。`Object { key, alt, name }` の `key` は描く側が解決する（[[waritsuke-qt]] と
[[waritsuke-svg]] は原稿のフォルダからのパス）。表示リストには `DisplayItem::Object`（`PlacedObject`：`key`、矩形、
重なりの深さ）が出る。

- インライン（`InlineObject`）：行の方向の長さと取る行数。`ObjectWrap::Expand` は行送りを広げ、`RunAround` は段落の
  先頭に置いて後ろの行を回り込ませる。
- ブロック（`BlockObject`）：段落のように行を取る。
- 重ねて描くもの（`Overlay`）：ページの領域か名前の付いたオブジェクトの箱（`Anchor`）に、`Placement`（領域の辺からの
  距離）で置く。重なりの順は `Layer`（本文の上か下、高さ、名前で指定する上下）から決める。`repeat` で後ろの全ページに
  描く。
- ページの領域：`Page::regions`（`Region::Paper`・`TextBlock`・`Column(n)`・`Folio(n)`・`Notes(n)`（段の末尾の
  注の領域）・`Parallel(kind)`（並列注の領域）・`Named(name)`（飾りが公開した領域）と矩形）。飾りからは
  `PageInfo::regions`。

## 差分の通知

組版と表示が別のプロセスにある構成（Tauri のバックエンドなど）のため、`Layout::diff(&previous)` が `LayoutDiff`
（ページ数、描き直すページ、新しいフォント、診断が変わったか）を返す。ページの内容のハッシュは `Page::fingerprint()`
で、XXH3 で求める。求め方は API の説明にある。任意の `serde` feature で、表示リストの型と `LayoutDiff` に `Serialize` が付く。

## メモリ

`Engine` は段落の結果とフォントのキャッシュを持つ。今の文書で使わないフォントは組むたびに捨てる。全部捨てるのは
`Engine::clear_caches()`。

## 柱・ノンブル・飾り

ノンブルは `Pagination::folio_marks`（`FolioMark`）で組み込みのものを置ける。柱や罫は `layout_with` に渡すコールバックで描く。

```rust
use waritsuke_core::{Canvas, PageInfo, Scaled, TextStyle};

let layout = engine.layout_with(&doc, mode, &|info: &PageInfo, canvas: &mut Canvas| {
    let Some(title) = info.heading(1) else { return };
    let style = TextStyle { direction: info.direction(), size: Scaled(65536 * 8 / 10) };
    let text = canvas.typeset(title, style);
    let block = info.text_block();
    canvas.put(&text, (block.x, block.y - info.leading()));
});
```

- `PageInfo`：ページの位置と左右、ノンブル、紙と版面の矩形、柱に掲げる見出し。
- `Canvas`：文書のフォントで一行を組んで置く（`typeset`・`put`）、塗りつぶした矩形（`rule`）、外部オブジェクト
  （`object`）、名前を付けた領域の公開（`region`）。公開した領域は、文書の重ねて描くものから名前で指せる。
- 飾りは `Page::decorations` に本文と分けて入る。

詳しくは `cargo doc -p waritsuke-core --open`。
