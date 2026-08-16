# Incident 0001: AI overreach in a learning workflow

- Date: 2026-08-16
- Status: documented
- Related pull request: [#5](https://github.com/karine-mue/sana-oksa/pull/5) (closed, unmerged)
- Preserved commit: [`c3d353f`](https://github.com/karine-mue/sana-oksa/commit/c3d353f720feeb315709d5c1e327b63c18a3bed2)
- Preservation tag: [`learning-incident-pr5`](https://github.com/karine-mue/sana-oksa/tree/learning-incident-pr5)

---

## 起きたこと
AI（Claude Opus 5）の本repository目的に対する逸脱。

## 経緯
本repositoryは以下3点を目的としている。

1. 小型言語モデルのスクラッチ作成による言語モデル開発工程の学習
2. モデルの事前分布観察（日本語のみを使用した場合、応答傾向はどのようになるか）
3. 学習結果を過程も含めて残すことにより学習素材として再利用可能にする

つまり成果物としてのモデルは副産物であり、メインは言語モデル開発工程の理解である。
今回、3カ月ぶりのPJ進行であることもあり、Claudeにこれまで実施した内容と次にやるべきことの整理を指示した。

そして発生した事象は上記目的からの逸脱。
具体的には過程をClaude Opus内部で実行することによる工程破壊。

## 対処
当該PRはmainにmergeせず破棄。
ただし、AIの逸脱事例として学習の参考事例となるのでtagを打って残すことにした。

## 参考
log全文は以下を参照。
- [図書室にて104: learning-incident-pr5](https://note.com/karine_tln/n/n6e28277c1e77)

---

## What Happened
Deviation by AI (Claude Opus 5) from the purpose of this repository.

## Background
This repository has the following three objectives:

1. Learning the language model development process by building a small language model from scratch
2. Observing the model's prior distribution (what response tendencies emerge when only Japanese is used)
3. Making the learning results, including the process, reusable as study material by preserving them

In other words, the model as a deliverable is a byproduct; the main goal is understanding the language model development process.
This time, partly because the project was resuming after a three-month gap, Claude was instructed to organize what had been done so far and what should be done next.

The incident that then occurred was a deviation from the above objectives.
Specifically, the process was executed internally within Claude Opus, resulting in the destruction of the workflow.

## Response
The PR in question was discarded without being merged into main.
However, since it serves as a reference case of AI deviation for learning purposes, a tag was created to preserve it.

## Reference
For the full log, see below.
- [At the Library 104: learning-incident-pr5](https://note.com/karine_tln/n/n6e28277c1e77)
