# Laplan ( アーカイブ )

[English](README.md)

このリポジトリはアーカイブされています。初期構想としてまとめた KDL 宣言、および Petri net による到達可能性探索と 21 言語の双方向変換の文書一式は `main` ブランチから取り下げ、過去の履歴ごと [`archive/initial-concept`](https://github.com/barineco/laplan/tree/archive/initial-concept) ブランチに保存しています。

初期構想の検討が深まる中で、単一の中間表現へすべてを収める案はアーカイブし、次の四つの公開先へ責務を分離しました。

## 最新の案内先

### 理論基盤と最小の記法

公開リポジトリ [barineco-lab/epistemic-foundations](https://github.com/barineco-lab/epistemic-foundations) ( [公開サイト](https://barineco-lab.github.io/epistemic-foundations/) ) に、名前空間と論理依存を分離した集合と写像の最小の記法、観測商、構成的残余をまとめています。[導入](https://barineco-lab.github.io/epistemic-foundations/guide) および [集合と依存関係の最小の記法](https://barineco-lab.github.io/epistemic-foundations/foundations/sets-and-dependency-notation) から参照できます。

### 計算意味論の実用基盤とアダプター層

基盤 [barineco/necoherence](https://github.com/barineco/necoherence) は、実用プログラムから直接利用できる型検証・ゴール導出木の合成・多言語生成・残余を保つ実行状態機械を提供します。

### 観測と商への抽象化基盤

基盤 [barineco/neco-quotient](https://github.com/barineco/neco-quotient) は、型写像表現と 1 ステップの原子遷移を観測と商の概念へ抽象化して Lean 検証済みの精密化証明書照合・正規符号化・保持判定を提供します。

### AT Protocol の現行実装と五言語 SDK

公開リポジトリ [barineco/neco-atproto](https://github.com/barineco/neco-atproto) は、分離された上記基盤の上で AT Protocol のプロトコル実装・サーバー・CLI・ゴールとレシピの合成および五言語 SDK を提供します。発端となった課題の経緯は [ゴール・レシピと基盤構成](https://github.com/barineco/neco-atproto/blob/publish/docs/goals-and-foundations.md) にまとめています。
