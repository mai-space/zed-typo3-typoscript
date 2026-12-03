# TYPO3 TypoScript for Zed

Zed extension with language support for TypoScript (Setup / Constants).

## Features

- Syntax highlighting via [tree-sitter-typoscript](https://github.com/Teddytrombone/tree-sitter-typoscript)
- Brackets, CSS injection for `_CSS_DEFAULT_STYLE`
- Snippets (`page`, `FLUIDTEMPLATE`, conditions, `@import`)

## Install (development)

1. In Zed: `zed: install dev extension`
2. Select this directory
3. Open a `*.typoscript` file

## Scope

This extension only claims `.typoscript`. Page/User TSconfig lives in the sibling extension [zed-typo3-tsconfig](https://github.com/mai-space/zed-typo3-tsconfig) (same grammar, different suffixes).

## Credits

- Grammar & queries: [Teddytrombone/tree-sitter-typoscript](https://github.com/Teddytrombone/tree-sitter-typoscript) (MIT)
- Earlier Zed packaging: [obnoxieux/zed-typoscript](https://git.berlinskylarks.de/obnoxieux/zed-typoscript)
