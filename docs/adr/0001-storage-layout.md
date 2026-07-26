# ADR-0001: ストレージ配置（ext4 と E ドライブのハイブリッド）

- Status: accepted
- Date: 2026-07-26
- Related issue: #3
- Revision: 2026-07-26 同セッション内改訂。単一 `SANA_OKSA_DATA_ROOT` を、役割を明示する 2 ROOT（`WORK` / `ARCHIVE`）に分割。コード未依存の段階のため supersede せず本文更新。

## Context / なぜこの決定が必要か
リポジトリは WSL2 の ext4（仮想ディスク VHDX）上にあり、その VHDX は C ドライブ（NVMe SSD）を消費している。
WSL ext4 は 1007GB 中 695GB 使用・空き 262GB（73%）で、今後 checkpoint・生成サンプル・各種キャッシュが増える。
C の圧迫を避けつつ、学習・開発の I/O 速度を落とさない置き場の切り分けを決める必要がある。

## Decision / 採用案
**ハイブリッド構成**とし、置き場を役割で 2 ROOT に分ける。パスはコードへ直書きせず `.env` で外出しする（`.env` は追跡外、`.env.example` に例のみ追跡）。

- **`SANA_OKSA_WORK_ROOT`（ext4 / NVMe, 既定 `/home/ume_chan/sana-oksa-work`）**: 処理中データ。`interim/` `processed/` `tokenized/` 走行中 `checkpoints/` `cache/`。加えて `.git` / `.venv` / `src` / `docs` / SQLite / HF キャッシュもこの高速ディスク側（リポジトリ本体）に置く。
- **`SANA_OKSA_ARCHIVE_ROOT`（E: / HDD, 既定 `/mnt/e/sana-oksa-data`）**: コールド保存。生 export ZIP / 青空文庫原本 / アーカイブ済み checkpoint。

### なぜ ROOT を 2 つに分けるか
単一 ROOT だと、後続パイプラインが `tokenized/` や `checkpoints/` まで全部 HDD 側へ書く設計になりやすく、「アクティブデータは ext4」という方針と食い違う。ROOT を役割で分け、設定レベルで「速い所／遅い所」を固定することで、うっかり HDD へ書き込む事故を防ぐ。

**重要な注意**: `WORK_ROOT` は WSL の VHDX 上（＝ C の容量枠 262GB を共有）。分割が守るのは **速度** であり、**C の空きを守るのは「run 完了後に成果物を `ARCHIVE_ROOT` へ退避する運用」**。分割しただけでは C は減らない。

ディレクトリ構成:
```
SANA_OKSA_WORK_ROOT/            # ext4 (fast)
├── interim/  ├── processed/  ├── tokenized/
├── checkpoints/  └── cache/

SANA_OKSA_ARCHIVE_ROOT/         # E: HDD (cold)
├── raw/
│   ├── exports/{claude,gemini,chatgpt}/
│   └── aozora/
└── archived-checkpoints/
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
  - #4 のデータパイプラインは `SANA_OKSA_WORK_ROOT` / `SANA_OKSA_ARCHIVE_ROOT` を基点に読み書きする前提で設計する（生データは ARCHIVE、処理中は WORK）。
  - #2 のモデル規模が決まれば checkpoint サイズと必要容量が見積もれる。
