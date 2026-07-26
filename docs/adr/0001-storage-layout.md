# ADR-0001: ストレージ配置（ext4 と E ドライブのハイブリッド）

- Status: accepted
- Date: 2026-07-26
- Related issue: #3

## Context / なぜこの決定が必要か
リポジトリは WSL2 の ext4（仮想ディスク VHDX）上にあり、その VHDX は C ドライブ（NVMe SSD）を消費している。
WSL ext4 は 1007GB 中 695GB 使用・空き 262GB（73%）で、今後 checkpoint・生成サンプル・各種キャッシュが増える。
C の圧迫を避けつつ、学習・開発の I/O 速度を落とさない置き場の切り分けを決める必要がある。

## Decision / 採用案
**ハイブリッド構成**とする。

- **速度が要る物 → WSL ext4（C / NVMe）**: `.git` / `.venv` / `src` / `docs` / SQLite（run 管理 DB）/ Hugging Face キャッシュ / 走行中の checkpoint / tokenized dataset
- **低頻度・大容量 → E ドライブ（`/mnt/e/sana-oksa-data`）**: 生 export ZIP / 青空文庫原本 / 正規化前の中間データ / 完了後にアーカイブした checkpoint / 古い生成サンプル

パスはコードへ直書きせず、`.env` の `SANA_OKSA_DATA_ROOT`（既定 `/mnt/e/sana-oksa-data`）で外出しする。`.env` は追跡外、`.env.example` に環境非依存の例のみ追跡。

E 側のディレクトリ構成:
```
/mnt/e/sana-oksa-data/
├── raw/
│   ├── exports/{claude,gemini,chatgpt}/
│   └── aozora/
├── interim/
├── processed/
├── tokenized/
├── checkpoints/
└── cache/
```

## Alternatives / 代替案と却下理由
- **全部 ext4 に置く**: 最速だが C（VHDX 上限 ~1TB）を食い潰す。生 export ZIP（Gemini 2.8GB 等）は完全にコールドなので ext4 に置く価値がない → 却下。
- **将来 WSL 全体（VHDX）を E へ移設（`wsl --export` / `--import-in-place`）**: **E は HDD（WDC WD40EZAX, 回転ディスク）** と判明。ext4 を HDD に載せるとコード・git・コンパイル・SQLite の I/O が体感で遅くなる → 却下。C が本当に苦しくなった場合の移設先は E ではなく 2 本目の NVMe SSD を検討する。
- **tokenized dataset を E に置く**: 本コーパスは tokenize 後で数百 MB 程度（31GB RAM に載る）。速度メリットのある ext4 に置いても容量負担はごく小さい → ext4 に置く。

## Rationale / 選定理由
- `/mnt/e` は「9P 越し × HDD」の二重ペナルティがあり、特に mmap 系アクセス（HF `datasets` の Arrow、`tokenizers`、HF キャッシュ）で顕著に遅い/不安定。よってそれらは ext4 に置く。
- 学習中の checkpoint を毎回 HDD+9P へ書くと学習がストールしうるため、走行中は ext4、run 完了後に E へ `mv` してアーカイブする。
- SQLite は細かい同期書き込みがあり、drvfs/9P 上ではロック不整合・低速の懸念があるため ext4 に固定。
- 真に大きく増えるのは生 export ZIP・アーカイブ checkpoint・他プロジェクトの遺物であり、それらだけ E に逃がせば目的（これ以上 C を増やさない）を達成できる。

## Verification / 小さな検証
- 予想: 生 export ZIP を E へ移せば WSL ext4 の論理使用量は約 2.9GB 減る。ただし VHDX は自動で縮まないため C の物理空きは即座には戻らない。
- 確認方法（再現手順）:
  1. `df -hT /` を移動前後で比較（WSL ext4 の使用量）
  2. C の空きは `wsl --shutdown` 後に VHDX を圧縮（`wsl --manage <distro> --set-sparse true` もしくは `Optimize-VHD`）して初めて反映されることを確認
- 実測 / 結果: Claude 33MB・Gemini 2.8GB を `/mnt/e/sana-oksa-data/raw/exports/{claude,gemini}/` へ移動完了。E は 65G/3.6T 使用。（VHDX 圧縮による C 回収は「既存データ整理」時にまとめて実施予定）

## Learning notes / 学習メモ
- 分かったこと:
  - WSL の「空き 262GB」は VHDX 仮想上限に対する内部値で、C 物理の空き（676GB）とは別物。増加の頭打ちは VHDX 上限。
  - WSL 内でファイルを消しても VHDX は縮まない。C を回収するには shutdown → 圧縮が必須。
  - `/mnt/*`（drvfs/9P）は HDD だと特に遅く、mmap 用途に不向き。
- 分からなかった / 保留:
  - 2 本目の NVMe SSD の空き状況と用途（将来の VHDX 移設先候補として要確認）。
  - checkpoint の実サイズ（モデル規模確定＝#2 後に見積もる）。
- 次工程に効いてくること:
  - #4 のデータパイプラインは `SANA_OKSA_DATA_ROOT` を基点に読み書きする前提で設計する。
  - #2 のモデル規模が決まれば checkpoint サイズと必要容量が見積もれる。
