# Changelog

このプロジェクトの主な変更を記録します。版数は [Semantic Versioning](https://semver.org/) に従います。Chokei は npm に公開せず、GitHub のタグと Release で版を示します。

## [2.1.1] - 2026-12-07

2.1.1-rc.1 と同じ内容の正式版です（版番号のみ変更）。変更点は 2.1.1-rc.1 までの各項を参照してください。

## [2.1.1-rc.1] - 2026-11-26

### Added
- `LICENSE` を追加（#17）。`package.json` と README が示す CC BY-SA 4.0 の本文（legalcode）を置いた

## [2.1.0] - 2026-11-02

2.1.0-rc.1 と同じ内容の正式版です（版番号のみ変更）。変更点は 2.1.0-rc.1 までの各項を参照してください。

## [2.1.0-rc.1] - 2026-10-26

### Changed
- 入口の読み込みで変換が走らなくなった。変換は `pnpm run convert` で行う
- piconvert を実行時の依存から外した（devDependencies へ移動）
- npm に出さないことを package.json で明示した（`"private": true`）

## [2.0.2] - 2026-10-05

### Changed
- 変換器の正規化を実装し、生成物（`dist`）をリポジトリで管理するようにした
- README を英語を主・日本語（`README.ja.md`）を併記する二言語の構成にし、アイコン表を二言語で生成するようにした
- SVG→PNG の生成を phantomjs 系から sharp に置き換えた。配布しないツールを devDependencies へ移した
- 依存関係を更新

### Fixed
- README の画像リンクと表記を修正（#2）
