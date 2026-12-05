# waritsuke-qt

Qt 6 の層（cxx-qt 0.10）。ビルドの要件と API の一覧は [crates/waritsuke-qt/README.md](https://github.com/Kiri-Nakuni/waritsuke/blob/main/crates/waritsuke-qt/README.md)。

## QML

```qml
import Waritsuke

TypesetView {
    file: "sample-tate.tex"
    page: 0
    scaleMode: "width"
}
```

- 原稿は `text`（`baseDir` からフォントを探す）か `file`。`text` の変更は `debounceMs` の間に次の変更がなければ組む。組版は別のスレッドで行う。
- 文字の選択：`glyphAt(x, y)`、`selectionStart`・`selectionEnd`、`copySelection()`。

## C++（Widgets・CMake）

```cmake
find_package(Qt6 REQUIRED COMPONENTS Core Gui Qml Quick Widgets)
add_subdirectory(waritsuke/crates/waritsuke-qt waritsuke)
target_link_libraries(app PRIVATE Waritsuke::Qt)
```

- `TypesetDocument`（表示を持たない QObject）と `waritsuke::TypesetWidget`。
- `waritsuke::renderPage`：ページを `QImage` に描く。
- 外部オブジェクトは原稿のフォルダからのパスで画像を読んで描く。`TypesetWidget::setShowRegions`（QML は
  `showRegions`）でページの領域と外部オブジェクトの枠を重ねて描く（テスト用のエディタでは「領域」、Ctrl+R）。
- `cpp/paint.h`：QPainter で字形の並びを描く関数。

## 試す

```bash
QMAKE=/usr/bin/qmake6 cargo run -p waritsuke-qt --example editor -- tests/fixtures/sample-tate.tex
```
