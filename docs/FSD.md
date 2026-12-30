# FSD Aplikasi Kredit Motor

Dec 30, 2026

## Tujuan dan ruang lingkup

Aplikasi web untuk menghitung simulasi kredit motor, mengecek aturan DP, mengajukan kredit, lalu membuat kontrak beserta jadwal angsurannya setelah disetujui. Penggunanya karyawan perusahaan pembiayaan, bukan pelanggan. Semua data, bunga, dan aturan di dokumen ini karangan.

Project ini dibuat sebagai portofolio dan sarana belajar kerja junior .NET developer. Kode, nama produk, dan dokumen dari tempat training tidak dipakai.

### Pengguna

| Peran | Tugas di aplikasi |
| --- | --- |
| Petugas kredit | Melayani pelanggan, menghitung simulasi, mengisi dan mengirim pengajuan |
| Approver | Memeriksa pengajuan, lalu menyetujui atau menolak |

Pelanggan datang ke petugas dan tidak membuka aplikasi. Datanya diisi oleh petugas. Versi 1 belum punya login, jadi peran dipilih lewat tombol di menu. Ini hanya untuk demo, bukan pengamanan, dan wajib ditulis di README.

### Batas versi 1

| Versi 1 mengerjakan | Versi 1 tidak mengerjakan |
| --- | --- |
| Simulasi angsuran bunga flat | Bunga efektif atau anuitas |
| Cek DP dan tenor dari tabel aturan | Layar untuk mengubah aturan |
| Form pengajuan 3 langkah dan persetujuan satu tingkat | Persetujuan bertingkat |
| Jadwal angsuran | Pembayaran, denda, penagihan |
| Daftar kontrak dengan paging dan pencarian | Login dan hak akses |
| Unit test untuk rumus dan aturan | Camunda dan RabbitMQ |

Fitur di kolom kanan baru dibahas setelah versi 1 selesai dan bisa dibuka online.

### Istilah

| Istilah | Arti | Nama di kode |
| --- | --- | --- |
| Harga motor | Harga jual sebelum DP | Price |
| DP | Uang muka dari pelanggan | DownPayment |
| Pokok utang | Harga dikurangi DP | Principal |
| Tenor | Lama cicilan dalam bulan | TenorMonths |
| Bunga flat | Bunga dihitung dari pokok awal, tetap tiap bulan | AnnualFlatRatePercent |
| Angsuran | Yang dibayar pelanggan tiap bulan | InstallmentAmount |
| Pengajuan | Permintaan kredit yang menunggu keputusan approver | LoanApplication |
| Kontrak | Perjanjian kredit dari pengajuan yang disetujui | Contract |

## Fitur

Ada lima fitur. Tiap fitur dianggap selesai kalau semua kriterianya terpenuhi.

### F1. Simulasi kredit

Petugas memilih motor, mengisi DP dan tenor, lalu menekan Hitung.

- Hasil menampilkan pokok utang, total bunga, angsuran per bulan, dan angsuran terakhir.
- DP kurang dari batas: muncul pesan berisi DP minimal dalam rupiah.
- Tenor tidak punya aturan: muncul pesan bahwa tenor itu tidak tersedia.
- Simulasi tidak disimpan ke database.

### F2. Ajukan kredit (petugas)

Form dengan tiga langkah, bisa mundur tanpa kehilangan isian.

1. Pelanggan: cari pelanggan lama, atau isi pelanggan baru lalu klik Simpan Pelanggan. Data langsung tersimpan saat itu, jadi NIK ganda ketahuan di awal. Pelanggan tetap tersimpan walaupun pengajuan batal dikirim, dan datanya tidak bisa diubah di versi 1.
2. Motor: pilih dari daftar motor.
3. Pembiayaan: isi DP dan tenor, lalu lihat simulasi.

- Tombol Kirim baru aktif setelah simulasi berhasil.
- Backend menghitung ulang semuanya saat pengajuan dikirim. Angka dari browser tidak dipercaya.
- Pengajuan tersimpan dengan status Menunggu. Kontrak belum dibuat.

### F3. Persetujuan (approver)

```mermaid
flowchart LR
  A["Petugas kredit<br/>Isi form, kirim"] --> B["Menunggu<br/>Angka sudah dikunci"]
  B --> C["Approver<br/>Periksa, lalu putuskan"]
  C -->|tolak, isi alasan| D["Ditolak<br/>Selesai tanpa kontrak"]
  C -->|setuju| E["Disetujui<br/>Tidak bisa diubah lagi"]
  E --> F["Kontrak<br/>Dibuat beserta jadwal"]
```

Pengajuan yang sudah disetujui atau ditolak tidak bisa diputuskan ulang.

- Daftar pengajuan bisa disaring berdasarkan status. Yang Menunggu tampil lebih dulu.
- Halaman detail menampilkan data pelanggan, motor, dan hasil simulasi.
- Setuju: kontrak dan jadwal angsuran dibuat, lalu pengguna diarahkan ke detail kontrak.
- Tolak: alasan wajib diisi dan tampil di detail pengajuan.

### F4. Daftar kontrak

- Menampilkan nomor kontrak, pelanggan, motor, angsuran, dan tanggal.
- 10 baris per halaman, kontrak terbaru di atas.
- Bisa dicari berdasarkan nomor kontrak atau nama pelanggan.

### F5. Detail kontrak

- Tab Ringkasan: data pelanggan, motor, dan pembiayaan.
- Tab Jadwal: nomor angsuran, jatuh tempo, pokok, bunga, dan total.
- Jumlah kolom pokok sama persis dengan pokok utang.

## Aturan bisnis dan rumus

Aturan DP disimpan di tabel database, sedangkan rumus angsuran ditulis di kode C#. Alasannya: batas DP dan bunga bisa sering berubah, rumusnya tidak.

### Tabel aturan pembiayaan

| Kode | Kondisi | Tenor (bulan) | Min DP | Bunga flat per tahun |
| --- | --- | --- | --- | --- |
| R01 | Baru | 6–12 | 15% | 12% |
| R02 | Baru | 13–24 | 20% | 14% |
| R03 | Baru | 25–36 | 25% | 16% |
| R04 | Bekas | 6–12 | 25% | 18% |
| R05 | Bekas | 13–24 | 30% | 20% |

1. Cari aturan aktif yang kondisi motornya sama dan rentang tenornya memuat tenor yang diminta.
2. Tidak ada yang cocok: tolak dengan kode TENOR_NOT_AVAILABLE.
3. DP lebih kecil dari harga × min DP: tolak dengan kode DOWN_PAYMENT_TOO_LOW. DP yang pas di batas diterima.
4. DP sama dengan atau lebih besar dari harga motor: tolak dengan kode DOWN_PAYMENT_TOO_HIGH (422). DP negatif dianggap isian salah (400).
5. Harga, bunga, dan kode aturan disalin ke pengajuan saat dikirim, lalu ke kontrak saat disetujui. Kontrak lama tidak berubah walaupun tabel aturan diubah.

### Aturan status pengajuan

| Status sekarang | Aksi | Hasil |
| --- | --- | --- |
| Menunggu (Pending) | Setuju | Disetujui (Approved), kontrak dibuat |
| Menunggu (Pending) | Tolak dengan alasan | Ditolak (Rejected) |
| Menunggu (Pending) | Tolak tanpa alasan | Gagal, REJECT_REASON_REQUIRED |
| Disetujui atau Ditolak | Setuju atau tolak | Gagal, APPLICATION_ALREADY_DECIDED |

- Tanggal kontrak adalah tanggal pengajuan disetujui menurut WIB (Asia/Jakarta). Waktu kejadian tetap disimpan dalam UTC. Contoh: disetujui 31 Januari 2027 pukul 18.30 UTC berarti 1 Februari 2027 pukul 01.30 WIB, jadi tanggal kontraknya 1 Februari dan jatuh tempo pertamanya 1 Maret.
- Satu pengajuan paling banyak menghasilkan satu kontrak.

### Format nomor

| Nomor | Format | Contoh |
| --- | --- | --- |
| Pengajuan | APP-{tahun}-{6 digit} | APP-2027-000001 |
| Kontrak | KTR-{tahun}-{6 digit} | KTR-2027-000001 |

- Tahun memakai WIB. Enam digitnya dari sequence PostgreSQL, satu untuk pengajuan dan satu untuk kontrak.
- Urutan tidak diulang tiap tahun dan boleh ada nomor yang terlewat.
- Jangan memakai jumlah baris ditambah satu. Dua pengajuan yang masuk bersamaan bisa mendapat nomor yang sama.

### Rumus angsuran

```text
Pokok    = Harga - DP
Bunga    = Pokok x (Bunga per tahun / 100) x (Tenor / 12)
Angsuran = Pokok / Tenor + Bunga / Tenor
```

- Total bunga dibulatkan ke bawah ke rupiah penuh.
- Pokok per bulan dan bunga per bulan dibulatkan ke bawah masing-masing, baru dijumlah jadi angsuran. Jangan menjumlah dulu lalu membulatkan. Kasus G menguji ini.
- Sisa pembulatan pokok dan bunga masuk ke angsuran terakhir.
- Semua uang memakai tipe decimal. Tipe double bisa menghasilkan selisih kecil.
- Jatuh tempo pertama satu bulan setelah tanggal kontrak. Semua tanggal dihitung dari tanggal kontrak, jadi kontrak 31 Januari jatuh tempo 28 atau 29 Februari, lalu 31 Maret.

### Contoh untuk unit test

| Kasus | Harga | DP | Tenor | Hasil |
| --- | --- | --- | --- | --- |
| A. Baru | 20.000.000 | 4.000.000 | 12 | Bunga 1.920.000; angsuran 1.493.333; terakhir 1.493.337 |
| B. Baru | 25.000.000 | 5.000.000 | 24 | Bunga 5.600.000; angsuran 1.066.666; terakhir 1.066.682 |
| C. Bekas | 12.000.000 | 3.000.000 | 12 | Bunga 1.620.000; angsuran 885.000; terakhir 885.000 |
| D. Baru, DP kurang | 20.000.000 | 2.000.000 | 12 | Ditolak, DP minimal 3.000.000 |
| E. Baru, DP pas batas | 20.000.000 | 3.000.000 | 12 | Diterima |
| F. Bekas, tenor panjang | 12.000.000 | 6.000.000 | 36 | Ditolak, tenor tidak tersedia |
| G. Baru, uji pembulatan | 25.000.000 | 6.000.000 | 18 | Bunga 3.990.000; angsuran 1.277.221, bukan 1.277.222; terakhir 1.277.243 |
| H. Baru, DP sama dengan harga | 20.000.000 | 20.000.000 | 12 | Ditolak, DP terlalu besar |

## Rancangan teknis

Backend memakai ASP.NET Core di .NET 10, EF Core, dan PostgreSQL. Frontend memakai Angular dan TypeScript, test memakai xUnit. .NET 10 dipilih karena didukung sampai November 2028, sedangkan .NET 8 dan 9 berakhir 10 November 2026 (Microsoft).

### Alur satu request

```mermaid
flowchart TD
  A["Angular<br/>Tampilkan form, cek isian kosong, kirim data sebagai JSON"] -->|"POST /api/simulations"| B["SimulationsController<br/>Terima request, panggil service, balas dengan kode HTTP yang tepat"]
  B --> C["SimulationService<br/>Urutkan langkah: ambil motor, cek aturan, hitung, lalu kembalikan hasil"]
  C -->|"Langkah 1: cek aturan"| D["FinancingRuleService<br/>Cari aturan yang cocok, lalu cek DP minimal"]
  C -->|"Langkah 2: hitung"| E["InstallmentCalculator<br/>Rumus murni, tidak menyentuh database"]
  D -->|"EF Core mengubah kode C# jadi SQL"| F["PostgreSQL<br/>Simpan motor, aturan, pelanggan, dan kontrak"]
```

Jawabannya kembali lewat jalur yang sama sampai tampil di browser. Pengajuan dan persetujuan memakai pola yang sama, ditambah langkah simpan.

### Tabel database

| Tabel | Kolom penting | Fungsi |
| --- | --- | --- |
| customers | code (unik), full_name, nik (unik), phone, email | Data pelanggan |
| motorcycles | code (unik), brand, model, condition, price | Pilihan motor |
| financing_rules | code (unik), condition, min_tenor, max_tenor, min_down_payment_percent, annual_flat_rate_percent, is_active | Pengganti rule engine |
| loan_applications | application_number (unik), customer_id, motorcycle_id, price, down_payment, tenor_months, rate_percent, rule_code, installment_amount, status, reject_reason, submitted_at, decided_at | Pengajuan dan keputusannya |
| contracts | contract_number (unik), application_id (unik), customer_id, motorcycle_id, contract_date, price, down_payment, tenor_months, rate_percent, rule_code, installment_amount | Kontrak dan salinan angkanya |
| installments | contract_id, sequence, due_date, principal, interest, amount | Jadwal angsuran |

Saat disetujui, perubahan status, kontrak, dan jadwal disimpan dalam satu transaksi: berhasil semua atau batal semua. Nomor pengajuan yang unik di tabel kontrak mencegah kontrak ganda. API memakai nomor pengajuan, code dan contract_number, sedangkan id hanya dipakai di dalam database. Data demo wajib karangan, termasuk NIK.

### API

| Method dan alamat | Fungsi | Berhasil |
| --- | --- | --- |
| GET /api/motorcycles | Daftar motor | 200 |
| GET /api/customers?search= | Cari pelanggan | 200 |
| POST /api/customers | Tambah pelanggan | 201 |
| POST /api/simulations | Hitung simulasi | 200 |
| POST /api/applications | Kirim pengajuan | 201 |
| GET /api/applications?status=&page=1&pageSize=10 | Daftar pengajuan | 200 |
| GET /api/applications/{applicationNumber} | Detail pengajuan | 200 |
| POST /api/applications/{applicationNumber}/approve | Setujui, buat kontrak dan jadwal | 200 |
| POST /api/applications/{applicationNumber}/reject | Tolak dengan alasan | 200 |
| GET /api/contracts?page=1&pageSize=10&search= | Daftar kontrak | 200 |
| GET /api/contracts/{contractNumber} | Detail dan jadwal | 200 |

Kalau gagal: 400 untuk isian yang salah atau kosong, termasuk alasan penolakan, 404 untuk data tidak ditemukan, 409 untuk NIK yang sudah terdaftar atau pengajuan yang sudah diputuskan, dan 422 untuk aturan bisnis yang dilanggar. Semua error memakai format ProblemDetails dengan kode error dan pesan yang bisa dibaca pengguna.

Contoh request simulasi:

```json
{
  "motorcycleCode": "MTR-001",
  "downPayment": 4000000,
  "tenorMonths": 12
}
```

Contoh jawaban:

```json
{
  "ruleCode": "R01",
  "principal": 16000000,
  "annualFlatRatePercent": 12,
  "totalInterest": 1920000,
  "installmentAmount": 1493333,
  "lastInstallmentAmount": 1493337
}
```

### Susunan folder

```text
kredit-motor/
  docs/FSD.md
  docs/PROGRESS.md
  backend/KreditMotor.Api/
    Controllers/   pintu masuk request
    Services/      alur dan aturan bisnis
    Domain/        rumus dan class inti
    Data/          DbContext, migration, data awal
    Dtos/          bentuk data masuk dan keluar API
  backend/KreditMotor.Tests/
  frontend/
  README.md
```

## Cara kerja dan daftar tiket

Kerjakan satu tiket sampai selesai sebelum membuka tiket berikutnya. Setiap tiket meniru satu tugas yang biasa diterima junior developer.

### Siklus satu tiket

1. Pahami: baca bagian FSD terkait, tulis ulang tugasnya dengan kalimat sendiri.
2. Rencanakan: sebutkan file yang akan dibuat atau diubah, dan alasannya.
3. Buat branch: misalnya feature/T03-installment-calculator.
4. Tulis kode: potongan kecil, jalankan tiap kali ada perubahan.
5. Tes: unit test, lalu coba lewat Postman atau browser.
6. Commit dan buat pull request: tulis apa yang berubah dan cara mengetesnya.
7. Review: baca ulang kode sendiri, perbaiki, baru merge.
8. Catat: isi docs/PROGRESS.md dengan yang dipelajari dan yang masih bingung.

### Tahap 1: simulasi

- [ ] T01 Siapkan repo, project API, project test, dan README awal
- [ ] T02 Pelajari alur request lewat satu endpoint GET /api/health
- [ ] T03 Buat InstallmentCalculator beserta unit test kasus A, B, C, dan G
- [ ] T04 Sambungkan PostgreSQL dengan EF Core, buat tabel motor dan aturan, isi data awal
- [ ] T05 Buat FinancingRuleService beserta unit test kasus D, E, F, dan H
- [ ] T06 Buat POST /api/simulations dan GET /api/motorcycles, tes lewat Postman
- [ ] T07 Buat halaman simulasi di Angular

Tahap 1 selesai: simulasi jalan dari browser sampai database, dan repo sudah layak ditaruh di CV.

### Tahap 2: pengajuan dan persetujuan

- [ ] T08 Buat tabel dan API pelanggan
- [ ] T09 Buat tabel pengajuan dan API untuk mengirim serta melihat pengajuan
- [ ] T10 Buat form pengajuan 3 langkah di Angular
- [ ] T11 Buat tabel kontrak dan pembuat jadwal angsuran beserta unit test
- [ ] T12 Buat API setuju dan tolak dengan satu transaksi, beserta unit test aturan status
- [ ] T13 Buat halaman approver dan tombol ganti peran di Angular

### Tahap 3: siap dipamerkan

- [ ] T14 Buat daftar kontrak dengan paging dan pencarian
- [ ] T15 Buat halaman detail dengan tab jadwal
- [ ] T16 Rapikan README: gambar layar, cara menjalankan, keputusan teknis, dan catatan bahwa peran hanya untuk demo
- [ ] T17 Pasang online dan jalankan test otomatis lewat GitHub Actions

### Kapan tiket dianggap selesai

- Kriteria di FSD terpenuhi dan semua test hijau.
- Tidak ada password atau connection string di GitHub.
- Kamu bisa menjelaskan fungsi setiap file yang diubah tanpa melihat catatan.
