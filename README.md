# doc-skills

文書づくりのための agent skill 集。Claude Code と Codex で使える。

## 何ができるか

| skill | 内容 |
|---|---|
| `svg-figure` | 文書に載せる説明図を `figures/<name>.svg` に手座標の SVG で描き、必要なら PNG も書き出す。md・html・docx のどこからでも同じ図を参照できる。「/svg-figure」「svg-figure を使って」と明示したときだけ動く |
| `visual-doc-html` | 人が読んで判断する文書を、図と操作が主の単一 HTML にする。読まずに、触って、選んで判断できる形にし、原本の Markdown は残して HTML は派生物として扱う。HTML 以外の場所で読まれる文書（共有設計書など）には使わない。「/visual-doc-html」「visual-doc-html を使って」と明示したときだけ動く |
| `plain-japanese` | 書き終えた日本語の文章（設計書・手順書・報告・返信）を、読み手が一度で読める文に整える。共通規則で整えたあと、文書の種類に合うレシピを 1 本だけ読んで確認する。何を書くかを決める作業と翻訳には使わない。「/plain-japanese」「plain-japanese を使って」と明示したとき、または AGENTS.md などの規約が名指ししたときに動く |

## install

```sh
npx skills add nnno/doc-skills -g -a claude-code -a codex -y
```

更新:

```sh
npx skills update -g
```

### Claude Code の plugin として入れる

```sh
claude plugin marketplace add nnno/doc-skills
claude plugin install doc-skills@doc-skills
```

Claude Code のセッション内なら `/plugin marketplace add nnno/doc-skills` → `/plugin install doc-skills@doc-skills` でも同じ。plugin として入れた場合、skill は `/doc-skills:svg-figure` で呼ぶ。

## 案件ごとの色表を指定する

`svg-figure` は既定の配色を持っている。案件のブランド色に合わせたいときは、そのプロジェクトの `AGENTS.md`（または `CLAUDE.md`）に色表のファイルを指定する。

```markdown
<!-- AGENTS.md -->
svg-figure の色表は `docs/brand-colors.md` を使う。
```

色表のファイルには、構造の 4 スロットだけを置く。

```markdown
<!-- docs/brand-colors.md -->
| スロット | 値 |
|---|---|
| 主線 | `#0d74ce` |
| 強調枠 | `#113264` |
| 淡い塗り | `#e6f4fe` |
| 面 | `#f9f9fb` |
```

状態色（成功・注意・危険）と文字色は、意味を保つため skill の既定値のまま使う。

## PNG 化には Chrome が要る

Google Docs・Keynote・PowerPoint に貼る場合や docx に落とす場合は、SVG を PNG にする。PNG 化は Google Chrome（または Chromium）の headless モードで行うので、Chrome をインストールしておくこと。SVG を描くだけなら不要。

## 帰属表示

`skills/plain-japanese/references/notation.md` は、『JTF日本語標準スタイルガイド（翻訳用）第4.0版』（一般社団法人 日本翻訳連盟、[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)）を改変して作成したもの。[PDF](https://www.jtf.jp/pdf/jtf_style_guide.pdf)

再配布・改変するときは、ファイル末尾の帰属表示を残すこと。

## License

MIT
