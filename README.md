# Sistem Log-Audit Kriptografi — Kelompok 4

Proyek UAS Mata Kuliah **Keamanan dan Integritas Data** (Semester Gasal 2026/2027)  
Program Studi S-1 Sains Data, FMIPA, Universitas Negeri Surabaya.

## Anggota Kelompok 4
| No | Nama Lengkap | NIM |
| --- | --- | --- |
| 1 | Anindya Saraswati Ayu Dewayani | 25031554020 |
| 2 | Manha Nadia Tara | 25031554243 |
| 3 | Adila Nurhidayati | 25031554249 |

## Deskripsi Proyek
Studi kasus membangun sistem pencatatan log transaksi simpan-pinjam koperasi mahasiswa yang menjaga integritas, urutan, dan autentikasi data menggunakan empat lapis kriptografi:
- **Hash Chain (SHA-256):** Menjaga integritas isi dan urutan antarbaris log.
- **Merkle Tree (SHA-256):** Membentuk ringkasan per *batch* (512 entri) dan bukti parsial satu entri.
- **HMAC-SHA256:** Memberi tag autentikasi simetris per baris untuk menahan penghitungan ulang *hash* tanpa kunci.
- **Tanda Tangan Digital (Ed25519):** Menandatangani *checkpoint* (nomor *batch*, jumlah entri, *Merkle root*, dan waktu) agar dapat diverifikasi secara independen oleh auditor eksternal hanya dengan kunci publik.

## Konfigurasi Eksperimen
- **Seed:** `4042`
- **Jumlah Entri:** `5.000`
- **Ukuran Batch Merkle:** `512` (daun ganjil diduplikasi)
- **Algoritma Tanda Tangan:** `Ed25519`
- **ID Konfigurasi:** `b04a3287`

## Struktur Berkas
- `Proyek_KID_2026_Audit_log.ipynb` — Kode utama implementasi sistem, simulasi serangan A1–A7, dan analisis performa.
- `konfig_kelompok.json` — Ringkasan parameter konfigurasi kelompok.
- `grafik1_deteksi.png` — Matriks deteksi 7 skenario serangan terhadap 3 verifikator (`V-hash`, `V-hmac`, `V-ttd`).
- `grafik2_waktu.png` — Perbandingan waktu verifikasi penuh vs bukti Merkle satu entri.

## Cara Menjalankan
1. Pastikan **Python 3.10+** sudah terpasang.
2. Instal pustaka yang dibutuhkan:
   ```bash
   pip install cryptography pandas matplotlib jupyter
