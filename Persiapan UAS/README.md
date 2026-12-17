# Persiapan UAS - AK2161 Teori Suku Bunga

Direktori ini berisi modul persiapan **Ujian Akhir Semester (UAS)** mata kuliah **AK2161 Teori Suku Bunga (Theory of Interest)** yang disusun berdasarkan arsip soal UAS & UTS ITB (2020--2026) serta silabus/SAP perkuliahan (Minggu ke-9 s.d. ke-15 + irisan materi UTS).

---

## 📄 Daftar Berkas per Topik

Setiap topik dilengkapi **1 file Latihan Soal + Pembahasan Lengkap** dan **1 file Cheatsheet 1 Lembar (Rumus yang Sering Keluar)**:

### 1. Topik 1 — Anuitas (Lebih Umum & Irisan UTS) *(Bab 05--08 & SAP Mg 9)*
- **[`Latihan_Soal_01_Anuitas.pdf`](Latihan_Soal_01_Anuitas.pdf)** ([`.tex`](Latihan_Soal_01_Anuitas.tex)): 8 soal terstruktur mencakup perpetuitas beda periode, perubahan suku bunga, diagram waktu terputus (irisan UTS), anuitas frekuensi pembayaran $\neq$ pemajemukan ($a_{\angl{n}}^{(m)}$, $s_{\angl{n}}^{(m)}$), deret aritmatika/geometrik + inflasi, anuitas kontinu ($\bar{s}_{\angl{n}}$), serta arus kas & *force of interest* variabel.
- **[`Cheatsheet_01_Anuitas.pdf`](Cheatsheet_01_Anuitas.pdf)** ([`.tex`](Cheatsheet_01_Anuitas.tex)): Rangkuman rumus inti konversi bunga, anuitas dasar, frekuensi berbeda, anuitas kontinu, deret bertumbuh, perubahan bunga/inflasi, dan jebakan klasik.

### 2. Topik 2 — Amortisasi & Sinking Fund *(Bab 09--11 & SAP Mg 10--11)*
- **[`Latihan_Soal_02_Amortisasi_Sinking_Fund.pdf`](Latihan_Soal_02_Amortisasi_Sinking_Fund.pdf)** ([`.tex`](Latihan_Soal_02_Amortisasi_Sinking_Fund.tex)): 8 soal pola UAS mencakup jadwal amortisasi & rumus langsung ($I_t, P_t, B_t$), pelunasan tambahan di tengah tenor, revisi suku bunga, gagal bayar sementara, *sinking fund* dengan bunga berubah, perbandingan amortisasi vs SF, skema hibrida, cicilan menurun, serta amortisasi kontinu.
- **[`Cheatsheet_02_Amortisasi_Sinking_Fund.pdf`](Cheatsheet_02_Amortisasi_Sinking_Fund.pdf)** ([`.tex`](Cheatsheet_02_Amortisasi_Sinking_Fund.tex)): Rangkuman rumus amortisasi, skenario revisi tengah tenor, *sinking fund*, perbandingan amortisasi vs SF, pembayaran bervariasi, dan amortisasi kontinu.

### 3. Topik 3 — Obligasi (Fokus Pola UAS) *(Bab 12--14 & SAP Mg 12--13)*
- **[`Latihan_Soal_03_Obligasi.pdf`](Latihan_Soal_03_Obligasi.pdf)** ([`.tex`](Latihan_Soal_03_Obligasi.tex)): 8 soal pola UAS mencakup harga & jadwal amortisasi diskon/premium, porsi pokok kupon ke-$t$, sensitivitas harga terhadap perubahan *yield*, kupon bertahap, valuasi antar tanggal kupon (teoritis, semi-teoritis, praktis), *callable bond* bertingkat, *putable bond*, dan *serial bonds* (Makeham).
- **[`Cheatsheet_03_Obligasi.pdf`](Cheatsheet_03_Obligasi.pdf)** ([`.tex`](Cheatsheet_03_Obligasi.tex)): Rangkuman 4 rumus harga, rumus langsung amortisasi, matriks 3 metode antar kupon, *callable/putable*, *serial bonds* (Makeham), dan jebakan klasik.

### 4. Topik 4 — Struktur Suku Bunga, Durasi, Konveksitas & Imunisasi *(Bab 15 & SAP Mg 14--15)*
- **[`Latihan_Soal_04_Term_Structure_Durasi_Imunisasi.pdf`](Latihan_Soal_04_Term_Structure_Durasi_Imunisasi.pdf)** ([`.tex`](Latihan_Soal_04_Term_Structure_Durasi_Imunisasi.tex)): 8 soal mencakup inflasi & *real interest rate*, *yield curve* (*spot* & *forward rate*), *Macaulay* & *modified duration*, durasi portofolio & konveksitas (orde 1 & 2), imunisasi Redington (3 syarat), *full immunization*, *asset-liability matching* (*dedication*), dan durasi perpetuitas.
- **[`Cheatsheet_04_Term_Structure_Durasi_Imunisasi.pdf`](Cheatsheet_04_Term_Structure_Durasi_Imunisasi.pdf)** ([`.tex`](Cheatsheet_04_Term_Structure_Durasi_Imunisasi.tex)): Rangkuman persamaan Fisher, hubungan *spot/forward rate*, rumus durasi & konveksitas, aproksimasi perubahan harga, syarat imunisasi Redington vs *full immunization*, serta jebakan klasik.

---

## ⚙️ Kompilasi Ulang LaTeX

```powershell
cd "Persiapan UAS"
pdflatex -interaction=nonstopmode -disable-installer Latihan_Soal_01_Anuitas.tex
pdflatex -interaction=nonstopmode -disable-installer Cheatsheet_01_Anuitas.tex
pdflatex -interaction=nonstopmode -disable-installer Latihan_Soal_02_Amortisasi_Sinking_Fund.tex
pdflatex -interaction=nonstopmode -disable-installer Cheatsheet_02_Amortisasi_Sinking_Fund.tex
pdflatex -interaction=nonstopmode -disable-installer Latihan_Soal_03_Obligasi.tex
pdflatex -interaction=nonstopmode -disable-installer Cheatsheet_03_Obligasi.tex
pdflatex -interaction=nonstopmode -disable-installer Latihan_Soal_04_Term_Structure_Durasi_Imunisasi.tex
pdflatex -interaction=nonstopmode -disable-installer Cheatsheet_04_Term_Structure_Durasi_Imunisasi.tex
```
