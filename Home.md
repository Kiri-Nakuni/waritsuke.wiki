# Waritsuke（割付）

Qt から使う、和文の縦組・横組のインクリメンタル組版ライブラリ。準拠の目標は W3C の「日本語組版処理の要件」（JLReq）。

要件定義と設計の正本はこの Wiki にある。版と一緒に変わる文書（変更の記録、今の制限、記法の仕様、JLReq の規則の書き出し）の正本はリポジトリにある。

- [[要件定義|Requirements]]（版の計画）
- [[設計|Design]]
- [記法の仕様](https://github.com/Kiri-Nakuni/waritsuke/blob/main/docs/texlike.md)
- [JLReq の規則の書き出し](https://github.com/Kiri-Nakuni/waritsuke/blob/main/docs/jlreq-rules.md)
- [今の制限](https://github.com/Kiri-Nakuni/waritsuke/blob/main/LIMITATIONS.md)
- [変更の記録](https://github.com/Kiri-Nakuni/waritsuke/blob/main/CHANGELOG.md)

## クレート

| クレート | 役割 | 依存 |
|---|---|---|
| [[waritsuke-core]] | 組版の本体。`Document` を受け取り、表示リスト `Layout` を返す | なし（入出力もしない） |
| [[waritsuke-texlike]] | テスト用の記法（フロントマター＋LaTeX 風）の解析と、フォントの名前での指定 | core、fontdb |
| [[waritsuke-qt]] | Qt 6 の層（QML・Widgets・QPainter） | core、texlike、cxx-qt |
| [[waritsuke-svg]] | 確認用：表示リストを SVG に描く | core |
| [[waritsuke-xdv]] | 表示リストを XeTeX の XDV に書く（xdvipdfmx で PDF にする） | core |

データの流れ：

```text
原稿 ──texlike──▶ Document ──core（Engine）──▶ Layout ──qt / svg / xdv──▶ 画面・SVG・XDV（PDF）
```
