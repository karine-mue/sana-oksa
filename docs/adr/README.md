# ADR (Architecture / Analysis Decision Records)

小型LM開発の中で行った**実質的な判断**を、決定単位で1ファイルずつ残す。
「なぜそう決めたか」「何を捨てたか」「予想と実測がどうズレたか」を後から追えるようにするのが目的。

## ルール
- ファイル名: `NNNN-短いタイトル.md`（連番、ゼロ埋め4桁）
- 1つの決定 = 1ファイル。Issue単位ではなく**決定単位**。
- 軽い作業（雛形コピー、設定ファイルの微修正など）はADRにせず、該当docsに数行残すだけでよい。
- 決定を後で覆したら、新しいADRを作り、旧ADRの Status を `superseded by ADR-NNNN` にする（消さない）。
- 雛形は [`template.md`](template.md)。

## 一覧
| No. | タイトル | Status | Issue |
|---|---|---|---|
| [0001](0001-storage-layout.md) | ストレージ配置（ext4 と E ドライブのハイブリッド） | accepted | #3 |
