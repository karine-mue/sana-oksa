# Execution environment

Captured: 2026-07-26

## Platform

- Host OS: Windows 11
- Guest OS: Ubuntu 24.04 LTS
- Runtime: WSL 2.7.11.0
- Linux kernel: 6.18.33.2-2
- Architecture: x86_64

## Compute

- CPU: Intel Core Ultra 7 265KF
- Logical CPUs available to WSL: 20
- System memory: 31 GiB
- Swap: 8 GiB
- GPU: NVIDIA GeForce RTX 4070
- VRAM: 12,282 MiB
- Compute Capability: 8.9
- GPU power limit: 200 W
- NVIDIA driver: 591.86
- Driver-reported CUDA compatibility: 13.1

## Software

- Python: 3.13.11
- PyTorch: not installed at the time of capture
- CUDA Toolkit (`nvcc`): not installed

## Learning notes / CUDA runtime

- **PyTorch 実行に CUDA Toolkit の別建て（システムインストール）は不要。** CUDA 関連は3層に分けて考える:
  - **NVIDIA ドライバ**: GPU 本体を動かす層。ホスト（Windows 側）に1つだけあればよい。本環境は 591.86（driver-reported CUDA 13.1 互換）で導入済み。
  - **CUDA ランタイム**（cudart / cuBLAS / cuDNN 等）: 実行環境ごとに必要。pip の torch wheel（`cu124` 等のビルド）に**同梱**されるため、venv に `pip install torch` するだけで揃う。
  - **CUDA Toolkit（nvcc）**: ソースから自前 CUDA カーネルをコンパイルする開発一式。通常のスクラッチ学習では**不要**。
- 以前 miniconda + unsloth で CUDA が使えたのは、conda が `cudatoolkit` を**その環境の中に**入れていたため（システム CUDA を使っていたわけではない）。pip の torch wheel も同じく必要なランタイムを wheel 内に抱えるので、**venv + PyTorch でも「環境ごとに CUDA が入る」構図は同じ**。
- ホスト側で必要なのはドライバのみ。ドライバは後方互換なので、新しめの 591.86 なら現行のどの torch CUDA ビルドでも動く。
- 導入と確認:
  ```bash
  python -m venv .venv && source .venv/bin/activate
  pip install torch --index-url https://download.pytorch.org/whl/cu124
  python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
  ```
- **WSL 特有の注意**: WSL の中に Linux 版 NVIDIA ドライバを入れてはいけない（ドライバは Windows 側にあり `/usr/lib/wsl/lib` 経由で見えている。入れると壊れる）。将来 nvcc で自前カーネルをコンパイルする場合も、通常の Toolkit ではなく **`WSL-Ubuntu` 用の CUDA Toolkit パッケージ**（ドライバを上書きしない版）を使う。当面のスクラッチ学習では出てこない。

## Storage policy

- Active working set: NVMe-backed WSL ext4
- Cold archive: 4 TB HDD mounted through WSL
- Live checkpoints and SQLite run database remain on ext4
- Raw exports and completed checkpoint archives are stored on HDD