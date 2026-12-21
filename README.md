# CNN 4 kelas (cat, dog, deer, horse) untuk XC7S25, mengikuti FHA/AFHA Thejaswini et al. (2025)

Paket ini berisi semua kode untuk tugas LSI Design Contest 2027 Class 1 Level 3:
training, model acuan bit-exact, RTL Verilog, testbench, skrip Vivado, dan
generator laporan IEEE. Dataset CIFAR-10 tidak ikut dikemas; unduh sendiri
(lihat langkah 1).

## Isi folder

| Folder | Isi |
|---|---|
| `py/lsi4.py` | training PyTorch (float, lalu QAT 8 bit), sapuan pruning, golden model integer, perintah `photos` untuk foto nyata |
| `py/amac_ref.py` | model AMAC bit demi bit (Fig. 8, eq. (11)-(15) paper) |
| `py/export_hex.py` | tulis isi ROM (`*.hex`), `params.vh`, citra uji, dan semua nilai antara (`expected.json`) |
| `py/compare_rtl.py` | bandingkan jejak simulasi RTL dengan golden model, lapis demi lapis |
| `py/run_verify.py` | sapuan verifikasi sistem dengan Verilator (6 varian x 5 setelan paralelisme) |
| `py/check_unit.py` | testbench per modul dengan Icarus Verilog |
| `rtl/` | RTL: `cnn_top.v`, `conv_unit.v`, `fc_unit.v`, `dot_engine.v`, `adder_tree.v`, `mul8.v`, `amac.v`, `mult_exact.v`, `requant_relu.v`, `pool_max.v`, `ram_sdp.v`, `rom_sync.v` |
| `tb/` | testbench sistem (`tb_top.v`) dan per modul |
| `mem_fha/`, `mem_afha/` | isi ROM siap pakai untuk Vivado (bobot hasil training) |
| `vivado/build_xc7s25.tcl` | sintesis + implementasi XC7S25CSGA225-1, keluarkan report_utilization dan report_timing_summary |
| `scripts/yosys_estimate.sh` | estimasi resource cepat dengan Yosys (bukan pengganti Vivado; angkanya sedikit berubah menurut isi bobot) |
| `results/` | hasil yang sudah dijalankan: verifikasi, uji modul, estimasi Yosys, uji mutasi |
| `report/` | generator laporan (`isi_v2.py` + `facts.py` + `bangun.py`) dan gambar |

## Parameter penting di `cnn_top`

- `APPROX` 0 = MAC eksak (FHA), 1 = AMAC (AFHA).
- `PRUNE` 0/1, `PMODE` 0 = di atas TH dijepit ke TH, 1 = jadi 127. `TL`, `TH` ambang.
- `PO1`, `PO2`: cabang kanal keluaran C1 dan C2 (unfolding). `PI1`, `PI2`: pengali FC I dan FC II.
  Jumlah pengali = 3*PO1 + 16*PO2 + PI1 + PI2. Bawaan 8-2-8-8 = 72 pengali (DSP XC7S25 ada 80).
- `SH1`, `SH2`, `SH3`: shift requantisasi tiap lapis (diisi otomatis dari `params.vh`).

## Langkah reproduksi

### 1. Training (Google Colab, GPU)

```
!wget -q https://www.cs.toronto.edu/~kriz/cifar-10-python.tar.gz
!tar xzf cifar-10-python.tar.gz
!python lsi4.py train --data-dir ./cifar-10-batches-py --out lsi4_model.json
```

Hasil: `lsi4_model.json` (bobot integer, shift, ambang pruning, semua akurasi dan log).
Salin ke `results/lsi4_model.json`.
Berkas ini (sudah ada di `results/`) juga memuat 200 citra uji CIFAR-10 (`test_subset`) yang
dipakai sebagai stimulus verifikasi; dataset lengkapnya tidak ikut dikemas.

### 2. Ekspor isi memori

```
python py/export_hex.py --model results/lsi4_model.json --out mem --variant fha_exact --n 20
```

Varian lain: `amac_only`, `prune_only_clamp`, `prune_only_literal`, `afha_clamp`, `afha_literal`.
Setelan paralel: `--po1 8 --po2 2 --pi1 8 --pi2 8`.

### 3. Verifikasi

Butuh Verilator (5.x) dan Icarus Verilog (12.x).

```
python py/run_verify.py --model results/lsi4_model.json --random 1 2 --n 20 --work sim/run
python py/check_unit.py --mem sim/run/<salah_satu_kasus>/mem --work sim/unit
```

Keduanya keluar dengan kode 1 bila ada satu saja nilai yang berbeda.

### 4. Sintesis Vivado (di laptop kalian, Windows)

Folder memori sudah disiapkan di zip, jadi langkah 2 tidak perlu diulang:

| Folder | Varian | Setelan PO1-PO2-PI1-PI2 | Pengali |
|---|---|---|---|
| `mem_fha` | FHA, MAC eksak | 8-2-8-8 | 72 (DSP) |
| `mem_afha` | AFHA, AMAC + pruning (clamp, TL=5, TH=76) | 4-1-4-4 | 36 (logika) |

Keduanya diekspor dari `results/lsi4_model.json` (bobot hasil training) dan
keduanya sudah lolos uji bit-exact Verilator. Skrip membaca varian dan setelan
paralel langsung dari `params.vh` di folder itu.

1. Ekstrak zip, misalnya ke `C:/LSI2027_CNN4_kode`. Hindari folder dengan spasi
   atau OneDrive.
2. Buka menu Start, ketik **Vivado Tcl Shell**, buka (misalnya "Vivado 2025.2 Tcl Shell").
3. Ketik perintah ini satu per satu (pakai garis miring `/`, bukan `\`):

```
cd C:/LSI2027_CNN4_kode
set argv {mem_fha 10.0}
source vivado/build_xc7s25.tcl
```

   Tunggu sampai muncul `SELESAI.` (bisa 10 sampai 30 menit). Lalu varian kedua:

```
set argv {mem_afha 10.0}
source vivado/build_xc7s25.tcl
```

4. Hasilnya:
   - `vivado/out_fha_8-2-8-8_10.0ns/ringkasan.txt`
   - `vivado/out_afha_4-1-4-4_10.0ns/ringkasan.txt`

   Di folder yang sama ada `utilization.rpt`, `timing_summary.rpt` dan `power.rpt`.
5. Kirim kedua `ringkasan.txt` itu. Angkanya dipindah ke Tabel sintesis laporan.

Kalau WNS di ringkasan negatif, jalankan ulang dengan periode lebih besar,
misalnya `set argv {mem_fha 12.0}`. Alternatif dari Command Prompt biasa
(bila `vivado` ada di PATH):
`vivado -mode batch -source vivado/build_xc7s25.tcl -tclargs mem_fha 10.0`.

### 5. Laporan

```
cd report
python fig/fig_arch.py fig/fig1_arch.svg && python fig/fig_conv.py fig/fig2_conv.svg
cairosvg -s 4 fig/fig1_arch.svg -o fig/fig1_arch.png && cairosvg -s 4 fig/fig2_conv.svg -o fig/fig2_conv.png
python fig/trim.py fig/fig1_arch.png fig/fig2_conv.png      # gambar 1 dan 2 (*_t.png)
python fig/fig_sweep.py                               # gambar 3, setelah ada lsi4_model.json
python bangun.py LSI2027_Final_Report_v2.docx
soffice --headless --convert-to pdf LSI2027_Final_Report_v2.docx
```

Semua angka diambil dari berkas di `results/` dan `vivado/out_*/ringkasan.txt`.
Angka yang belum ada tertulis `[ISI: ...]`.

## Yang sudah dan belum dibuktikan

- Sudah: training Colab (`results/lsi4_model.json`): float 80,23%, FHA 8 bit 80,75%,
  AFHA (clamp) 77,45% pada 4.000 citra uji.
- Sudah: RTL bit-exact dengan golden model di semua nilai antara, dengan bobot terlatih
  dan bobot acak (Verilator, 42 kasus, `results/verify_trained.json`; Icarus, semua
  testbench modul, `results/unit_trained.json`), jumlah siklus dari simulasi.
- Estimasi saja: LUT, FF, BRAM, DSP dari Yosys (`results/yosys/`).
- Belum: timing dan resource Vivado, hasil di papan ZERO7, foto nyata, dan kamera.

## Sumber

- P. Thejaswini, G. Suresh, V. Chiraag, S. Nandi, "Approximate CNN Hardware Accelerators for
  Resource Constrained Devices," IEEE Access 13, 2025, doi:10.1109/ACCESS.2025.3529668.
- Panduan LSI Design Contest 2027 Class 1 Level 3.
- CIFAR-10 (Krizhevsky, 2009).
