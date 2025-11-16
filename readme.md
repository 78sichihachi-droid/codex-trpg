
# CodexTRPG リポジトリ概要

このリポジトリは、「ChatGPT / Codex をTRPGのシステム・シナリオ・マスタリングに使う」ための作業場です。

- 人間が読むためのルールブックというより、**AIと人間GMが共有するノート**として設計されています。
- 目的は、システム作成・シナリオ生成・マスタリングの流れを、フォーマットとガイドで統一し、毎回「そこそこちゃんと遊べる」ものを安定して出せるようにすることです。

## ディレクトリ構成

- `systems/`
  - 各TRPGシステムごとのルールファイルと、シナリオを配置する。
  - 例: `systems/ink_pact/ink_pact.md`（システム）、`systems/ink_pact/scenarios/001_滲む署名.md`（シナリオ）
- `formats/`
  - システム定義用フォーマット: `formats/system_format.md`
  - シナリオ定義用フォーマット: `formats/scenario_format.md`
- `guides/`
  - システム作成ガイド: `guides/system_creation_guide.md`
  - シナリオ生成ガイド: `guides/scenario_generation_guide.md`
- `gm_guides/`
  - マスタリングガイド: `gm_guides/mastering_guide.md`

## 想定する3つのフェーズ

1. **システム作成**
   - `guides/system_creation_guide.md` の手順に従って、`formats/system_format.md` を埋めたシステムファイル（`systems/<system_id>/<system_id>.md`）を作る。
   - システム固有のギミックや、シナリオ生成時の注意事項もここにまとめておく。

2. **シナリオ生成**
   - `AGENTS.md` で定義した「シナリオ生成API」に従い、`guides/scenario_generation_guide.md` と `formats/scenario_format.md` を使ってシナリオを生成する。
   - シナリオ生成は、ステップ1だけユーザにメタ情報を尋ね、以降はファイル出力とセルフ推敲を繰り返しつつ内部で完結させる。

3. **マスタリング**
   - 実際にセッションを行うときは、`gm_guides/mastering_guide.md` を参照しつつ、
     - システムファイルでルールとギミック、世界観を把握し、
     - シナリオファイルでテーマ・感情の流れ・情報段階・シーン構成を確認する。
   - シナリオ生成ガイドの品質基準は、マスタリング時の「意識しておくべき観点」としても利用する。

## 使用上のメモ

- AGENT挙動（API的な使わせ方）は `AGENTS.md` にまとまっているため、新しいチャットで使うときはまずそこを読ませることを想定しています。

# 今後の展望

## キャンペーン

・キャンペーン計画書の作成。
・GMAIにセッション毎の結果を提出させ、キャンペーン計画に反映させるための出力ルール＆フォーマット

## リアルセッション

・実在するルールブックの解釈
・シナリオ案の作成
・シナリオの評価