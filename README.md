# LaTeX美文書作成入門 第10版 サポートページ

奥村晴彦，黒木裕介『［改訂第10版］LaTeX美文書作成入門』（技術評論社、2027年）

（実際には2026年12月28日発売ですが、ややこしいことに奥付には「2027年1月8日第10版第1刷発行」となっていますので、書誌情報としては2027年になるのだろうと思います。）

- [技術評論社のページ](https://gihyo.jp/book/2027/978-4-297-16145-3)
- [技術評論社PDF版販売ページ](https://gihyo.jp/dp/ebook/2026/978-4-297-16146-0)
- [Amazonのページ・紙版](https://www.amazon.co.jp/dp/4297161451)
- [Amazonのページ・Kindle版](https://www.amazon.co.jp/dp/B0HV9YC6LH)

## 入力例

第2章の最初の入力例です。手で打ち込んでどうしてもエラーになる場合は、以下をコピペしてやってみてください。

```latex
\documentclass{jlreq}
\begin{document}

アインシュタインは $E=mc^2$ と言った。

\end{document}
```

これでもエラーになるなら、日本語に対応していないpdfLaTeXが使われている可能性があります。次のようにすれば、マジックコメントに対応したシステムならLuaLaTeXが選ばれます。

```latex
% !TEX program = lualatex
\documentclass{jlreq}
\begin{document}

アインシュタインは $E=mc^2$ と言った。

\end{document}
```

## 内容訂正

まだありません。

## 表記上のミス

- p.174: 前節の例の文書ファイルongaku.tex → 172ページの文書ファイル例ongaku.tex
- p.187: 全角コンマ → 全角（2か所）
- p.193: 日本オペレーションズリサーチ学会 → 日本オペレーションズ・リサーチ学会

## おまけ

### 本書執筆中に見つけたTeX Live 2026のバグ（奥村により報告済み）

- luatexja: [\addjfontfeatures{Style=Ruby} が和文フォントに反映されない](https://github.com/luatexja/luatexja/issues/51) **20261004.0修正済**
- jlreq: [別行見出しの直前で改ページされると、目次のページ番号とリンク先が前のページになる](https://github.com/abenori/jlreq/issues/157) **2026-12-22修正済**
- jlreq: [\DocumentMetadata 使用時にクラス読み込みで \__jlreq_complements_setup_amsthm_theoremstyle: が未定義エラーになる（TeX Live 2026 の11月更新以降）](https://github.com/abenori/jlreq/issues/154) **2026-12-22修正済**
- amsmath + unicode-math: [[amsmath] Regression in v2.18e: \genfrac with macro delimiters (e.g., \{, \}, \langle) fails under LuaLaTeX + unicode-math](https://github.com/latex3/unicode-math/issues/680) [https://github.com/latex3/unicode-math/pull/681](上流では修正済)だがTeX Liveには降りてきてない
- fontsetup: `fspfiraot.tex` の5行目と11行目 `BoldItalicFont=FiraSans-BookItalic.otf,%` は `BoldItalicFont=FiraSans-BoldItalic.otf,%` の間違い（2026-09-24メールで報告、2026-10-08返信いただいた）

### 本書執筆中に見つけたTeX Live 2026のバグ（既知のバグだったもの）

- LuaTeX-ja: [verbatim 環境で改ページするとヘッダ内の xkanjiskip が無効になる](https://github.com/luatexja/luatexja/issues/59) **20261122.0修正済**
- LuaTeX: [Re: [LuaTeX] inconsistent behaviour of \mathit in TeX Live 2026](https://www.mail-archive.com/luatex@tug.org/msg08034.html) LuaTeX 1.24.0の `\mathit` バグ（おそらくTeX Live 2027で修正される）
- lua-unicode-math: [Assign mathcodes to remaining characters present in unicode-math-table but missing in MathClass.txt](https://github.com/zauguin/lua-unicode-math/commit/7ce46bf8522768e973a2f564b2040ae4b9d3e911) lua-unicode-mathで `\eth` など一部の文字が出ない
