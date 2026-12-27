# Hono×Deno工房ノート — バックエンドとフロント連携

Hono × Deno のバックエンドとフロントエンド連携のテクニック集。検索・カテゴリ絞り込み・コードコピー対応。

- 公開ページ: https://studysaltmuse.github.io/hono-deno-notes/
- 工房ハブ: https://studysaltmuse.github.io/
- 姉妹ノート: [HTML/CSS/JS](https://studysaltmuse.github.io/web-techniques/) / [Hono×Deno](https://studysaltmuse.github.io/hono-deno-notes/) / [bloxd.io](https://studysaltmuse.github.io/bloxd-notes/)

## 運用（工房ループ向け）

正本は工房内の `TECHNIQUES_HONO_DENO.md`。このページのデータ部分は
`tools/build_techniques.py` が正本から自動生成する（引数なしで3ノート全部、`hono-deno-notes` 指定でこのページだけ）。
新しいテクニックは正本に追記 → ビルド → このリポジトリの index.html を更新、の順。
工房ループで定期的に3ノートを順番に改善する。

index.html 1ファイル完結・外部依存なし。
