<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Bankita: antarmuka aplikasi mobile banking

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Bankita adalah antarmuka Flutter untuk bank digital. Alurnya mulai dari pengenalan, masuk dengan PIN dan kode verifikasi, lalu beranda dengan saldo, aktivitas terbaru, penawaran, dan pemilih mata uang.

**Bentuk produk:** aplikasi seluler Android dan iOS dengan ukuran responsif. Ini studi UI dengan data contoh, bukan bank sungguhan.

![Bankita](assets/app_preview.png)

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi bank harus terlihat tepercaya sejak awal, dengan langkah masuk yang jelas, saldo yang mudah dibaca, dan tanda berhasil setelah tiap tindakan. Proyek ini melatih alur itu dan memakai sizer agar tata letak menyesuaikan ukuran ponsel.

## Fitur

**Akses**
- Layar sambutan dan Get Started.
- Masuk, isian PIN dengan Lupa PIN, dan langkah kode verifikasi.
- Layar berhasil setelah verifikasi.

**Beranda**
- Sapaan, kartu saldo, dan aktivitas terbaru.
- Bagian penawaran dan kripto.
- Pemilih mata uang.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.0.1 <4.0.0`) |
| Antarmuka | sizer |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.10 atau rilis 3.x yang lebih baru (Dart SDK `>=3.0.1 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/bankita.git
cd bankita
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
