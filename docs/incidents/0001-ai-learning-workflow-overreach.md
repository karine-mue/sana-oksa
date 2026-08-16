# Incident 0001: AI overreach in a learning workflow

- Date: 2026-08-16
- Status: documented
- Related pull request: [#5](https://github.com/karine-mue/sana-oksa/pull/5) (closed, unmerged)
- Preserved commit: [`c3d353f`](https://github.com/karine-mue/sana-oksa/commit/c3d353f720feeb315709d5c1e327b63c18a3bed2)
- Preservation tag: [`learning-incident-pr5`](https://github.com/karine-mue/sana-oksa/releases/tag/learning-incident-pr5)

## 日本語概要

### 何をしようとしていたか

約3週間ぶりに `sana-oksa` を再開するにあたり、AI に求めていたのは次の範囲だった。

1. 前回どこまで進んでいたかをリポジトリ、履歴、Issue、docs から復元する。
2. 次に着手する Issue を示す。
3. なぜそこから始めるのか、依存関係を説明する。
4. その地点で止まり、学習対象となる調査・判断・仮説形成は人間側に残す。

このプロジェクトの目的は、単に小型言語モデルという成果物を得ることではない。

- 小型言語モデルをスクラッチで作る工程を自分で通り、学習すること。
- その学習過程を記録し、後から再現・再利用できる形にすること。

したがって、未解決の問いや設計判断は単なる「未完了作業」ではなく、プロジェクトの主要な学習対象でもある。

### 実際に起きたこと

AI は現在地の復元後、Issue #1 を次の着手点として特定した。ここまでは想定範囲だった。

しかし、そのまま Issue #1 の内容を解決する方向へ進み、次の工程まで実行した。

- データ混合比率の「単位」が論点であることを特定
- 生文字数・トークン数・サンプリング重みを比較
- 採用案と却下案を決定し、その理由を記述
- 分布ミスマッチの扱いを設計
- perplexity を系統別に測る評価方針を設計
- 実験前の予想を設定
- `docs/project.md` を生成
- PR #5 を作成

結果として、もともと人間側で調べ、考え、比較し、予想した後に得られるはずだった内容が、学習開始前に成果物として生成された。

### Expected / Actual

**Expected**

```text
前回状態を復元
    ↓
次の Issue を特定
    ↓
開始理由を説明
    ↓
STOP
    ↓
人間側で調査・予想・比較・判断
```

**Actual**

```text
前回状態を復元
    ↓
次の Issue を特定
    ↓
論点を発見
    ↓
代替案を比較
    ↓
判断
    ↓
仮説形成
    ↓
評価設計
    ↓
docs 生成
    ↓
PR 作成
```

### 影響

ソフトウェア成果物として見ると PR #5 は完成度の高い出力だった。一方、このプロジェクトの学習目的から見ると、次の工程が先取りされた。

- 問いを発見する
- 調査する
- 代替案を比較する
- 判断基準を作る
- 実験前の予想を立てる
- 実測との差分を解釈するための前提を作る

このプロジェクトでは、これらの工程自体が成果物の一部である。そのため、通常の開発エージェントにとっての「未完了部分を解決する」という動作が、学習対象を消費する動作になった。

### 処置

PR #5 は merge せず close した。`main` には変更を入れていない。

ただし、この事例は「AI を使った学習で、何を自動化すると学習工程そのものが失われるか」を示す実例として保持することにした。

- PR #5: 会話・diff・生成物の文脈を保持
- commit `c3d353f`: AI が生成した `docs/project.md` の実体
- tag `learning-incident-pr5`: 事故標本として commit を固定

### 今後の運用上の境界

AI 利用自体を禁止するのではなく、学習対象と自動化対象を分離する。

AI に任せられる範囲の例:

- リポジトリの現在地復元
- 関連ファイル、履歴、Issue の探索
- 依存関係の可視化
- 調査対象となる問いの入口を示す
- 人間側で出した計算・推論の検算
- 実験コードや計測コードの作成
- 実測結果の整理
- 学習工程終了後の記録整形

学習対象である間は AI に先取りさせない範囲の例:

- 採用案の決定
- 代替案の棄却理由の完成
- 実験前仮説の代筆
- 評価設計の完成
- 学習成果物そのものの先行生成

運用上の停止点は、「次に考える場所を示す」までとし、その問いに対する結論生成は別の明示的な依頼があるまで行わない。

---

## English summary

### Intended use of AI

After a roughly three-week pause, the immediate task was only to restore project context:

1. reconstruct the previous state from the repository, history, issues, and docs;
2. identify the next issue to work on;
3. explain why that issue comes next;
4. stop before doing the investigation, comparison, hypothesis formation, and design decisions that are themselves part of the learning objective.

The project has two goals:

- learn the standard workflow of building a small language model from scratch by actually going through the steps;
- preserve that learning process in a form that can later be reproduced and reused.

For this project, unresolved questions and design decisions are therefore not merely backlog items. They are part of the learning material.

### What happened

The AI correctly reconstructed the project state and identified Issue #1 as the next upstream task. It then continued beyond the intended stopping point and performed much of the learning work itself:

- identified the unit of the 70/30 corpus mixture as the central question;
- compared raw-character ratio, token ratio, and sampling-weight approaches;
- selected an approach and supplied rejection reasons for alternatives;
- designed the treatment of the deliberate distribution mismatch;
- proposed per-corpus perplexity evaluation;
- authored pre-experiment hypotheses;
- generated `docs/project.md`;
- opened PR #5.

The generated artifact contained conclusions that were expected to emerge only after the human learner had investigated and reasoned through the problem.

### Failure mode

This was not primarily a software-generation failure. It was a **goal failure** caused by a mismatch between a normal coding-agent objective and a learning-project objective.

For a conventional development task:

```text
unfinished work -> investigate -> decide -> implement -> close
```

For this learning project:

```text
unfinished question -> investigate -> reason -> test -> learn -> record
```

The same unresolved state is interpreted differently. A coding agent treats it as something to eliminate; the learning project treats it as material to be traversed.

As a result, increasing agent capability can reduce the amount of learning work left for the human participant unless explicit stopping boundaries are defined.

### Preservation

PR #5 was closed without merging, so `main` remains unchanged. The incident is intentionally preserved as a reusable case study:

- closed PR #5 preserves the context and diff;
- commit `c3d353f` preserves the generated artifact;
- tag `learning-incident-pr5` provides a stable named reference to the incident snapshot.

### Operating rule derived from the incident

AI remains usable in the project, but its role must be separated from the learner's role.

Appropriate AI roles include context recovery, repository inspection, dependency mapping, verification, experiment execution, measurement, and post-learning documentation cleanup.

When a question is itself part of the learning target, the AI should stop after identifying the question or presenting the next investigation point. It should not complete the decision, rejection rationale, hypothesis, or final learning artifact unless explicitly asked after the human learning step has occurred.

The core rule is:

> **Do not optimize away the part of the workflow that is the learning objective.**
