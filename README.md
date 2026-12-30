# Kredit Motor

Aplikasi web internal untuk perusahaan pembiayaan. Petugas kredit menghitung simulasi dan mengirim pengajuan kredit motor, lalu approver menyetujui atau menolaknya. Pengajuan yang disetujui menghasilkan kontrak beserta jadwal angsurannya.

Project ini dibuat sebagai portofolio dan sarana belajar.

> Status: masih dikerjakan. Saat ini baru kerangka backend dan project test. Fitur kredit, database, dan frontend belum dibuat.

## Teknologi

- Backend: ASP.NET Core (.NET 10)
- Test: xUnit
- Direncanakan: EF Core, PostgreSQL, Angular, dan TypeScript

## Cara menjalankan

Butuh .NET 10 SDK. Jalankan dari folder utama repo.

Menjalankan API:

```powershell
dotnet run --project backend/KreditMotor.Api
```

Menjalankan test:

```powershell
dotnet test backend/KreditMotor.slnx
```

## Catatan

- Versi 1 belum punya login. Peran petugas dan approver akan dipilih lewat tombol di menu. Ini hanya untuk demo, bukan pengamanan.
- Semua data, bunga, dan aturan pembiayaan di project ini karangan.