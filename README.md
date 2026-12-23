# AoL Operating Systems — Concurrent vs Parallel pada AI Workload (GPU)
**Beban kerja:** klasifikasi ras anjing (ImageWoof, 10 kelas) dengan MobileNetV2 (PyTorch).
**Yang dibandingkan:** cara menjalankan tugas — *sequential*, *concurrent* (thread), *parallel* (proses).
**Yang diukur:** waktu eksekusi dan VRAM.

## Cara menjalankan
1. Di Kaggle, pilih akselerator GPU T4 x2 dan nyalakan Internet.
2. Jalankan `run.ipynb` dari folder utama repo (Run All).
3. Uji dulu dengan `MODE = "quick"`, lalu ganti ke `"full"` di `parts/01_config.py`.

## Struktur
- `os_exp/`: fungsi inti (data, model, tugas, pengukur, strategi)
- `parts/`: tiap tahap eksperimen
- `run.ipynb`: menjalankan semua tahap berurutan

## Kebutuhan soal
| Kebutuhan soal | Ada di |
|---|---|
| Info komponen (CPU, GPU/VRAM, CUDA) | `parts/02_env.py` |
| Concurrent (thread, satu GPU) & parallel (proses) | `run_concurrent`, `run_parallel` |
| Ukur VRAM & waktu tiap strategi | `run_strategy` (torch + `nvidia-smi`) |
| Prioritas tugas | `PriorityQueue` (concurrent), urutan antrean + `os.nice` (parallel); buktinya Eksperimen 5b |
| Tidak saling mengganggu | Eksperimen 5a (`slowdown_x`) dan Eksperimen 3 |
| Diagnosis penghambat | Eksperimen 4 (waktu tunggu data, CPU, `num_workers`) |
| Optimasi VRAM (batch, mixed precision, cache) & hindari komputasi ulang | `parts/06_exp2_vram.py`, `prepare_base_weights` |
| Sinkronisasi (queue, semaphore, lock) | `run_concurrent`, `run_parallel` |
| Penanganan kegagalan (OOM, data rusak, flag/fallback) | `parts/07_exp3_kegagalan.py`, `run_task`, `SafeImageFolder` |
"# AOL_OS" 
"# AOL_OS" 
