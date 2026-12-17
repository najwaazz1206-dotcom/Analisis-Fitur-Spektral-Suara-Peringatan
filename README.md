# Analisis Komparatif Parameter Spektral Sinyal Sirene dan Alarm serta Ketahanannya terhadap Noise

Proyek Akhir Mata Kuliah Pengolahan Sinyal Digital, Semester Gasal 2026/2027

## Anggota

| Nama | NIM |
|---|---|
| Zaqia Ajeng Pramesthi | 25031554122 |
| Najwa Azzahra | 25031554169 |
| Syifa Nur Siami | 25031554210|

## Tujuan

Membandingkan ciri spektral suara sirene dan alarm (jam weker) dari dataset ESC-50 tanpa machine learning:

1. Apakah sirene dan alarm berbeda secara spektral?
2. Pada frekuensi berapa masing-masing bekerja?
3. Apakah kesimpulan dari 5 klip per kelas juga berlaku pada 40 klip per kelas?
4. Seberapa tahan ciri tersebut terhadap white noise dan pink noise (SNR 20 sampai -5 dB)?

Metode: FFT, STFT/spektrogram, centroid, bandwidth, roll-off, ZCR, MFCC, pelacakan nada dasar, dan penambahan noise pada SNR terukur. Seluruhnya ada di `code.ipynb`.

## Dataset

Audio **tidak disertakan** di repositori ini. Tanpa dataset, notebook berhenti dengan `FileNotFoundError`.

1. Unduh ESC-50: https://github.com/karolpiczak/ESC-50/archive/refs/heads/master.zip
2. Ekstrak di folder repositori sehingga susunannya seperti ini:

```
Analisis-Fitur-Spektral-Suara-Peringatan/
├── code.ipynb
├── README.md
├── requirements.txt
└── ESC-50-master/
    ├── audio/          (2000 berkas .wav)
    └── meta/esc50.csv
```

Halaman dataset: https://github.com/karolpiczak/ESC-50 (lisensi CC BY-NC, untuk penggunaan non-komersial).

## Pustaka

NumPy, SciPy, pandas, Matplotlib, dan Jupyter.

## Rujukan utama

- K. J. Piczak, "ESC: Dataset for Environmental Sound Classification," *Proc. ACM Multimedia*, 2015. https://doi.org/10.1145/2733373.2806390
- F. J. Harris, "On the use of windows for harmonic analysis with the discrete Fourier transform," *Proc. IEEE*, 66(1), 1978. https://doi.org/10.1109/PROC.1978.10837
- S. B. Davis dan P. Mermelstein, "Comparison of parametric representations for monosyllabic word recognition in continuously spoken sentences," *IEEE Trans. ASSP*, 28(4), 1980. https://doi.org/10.1109/TASSP.1980.1163420