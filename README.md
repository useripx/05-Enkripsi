<div align="center">

# 🔒 Enkripsi Teks Pro

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![AES-256](https://img.shields.io/badge/Encryption-AES--256-red?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Repo Size](https://img.shields.io/github/repo-size/useripx/05-Enkripsi?style=for-the-badge&color=blue)
![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-Free-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Selesai-brightgreen?style=for-the-badge)
![PyCryptodome](https://img.shields.io/badge/Library-PyCryptodome-yellow?style=for-the-badge)
![PyInstaller](https://img.shields.io/badge/Build-PyInstaller-orange?style=for-the-badge&logo=pyinstaller&logoColor=white)
![Inno Setup](https://img.shields.io/badge/Installer-Inno_Setup-7289DA?style=for-the-badge)
![Semester](https://img.shields.io/badge/Semester-1-blueviolet?style=for-the-badge)

**Aplikasi enkripsi dan dekripsi teks menggunakan algoritma AES-256-bit (CBC mode).**

*Dibuat oleh Yogi Ario — Proyek Semester 1*

---

</div>

## 📖 Deskripsi

Aplikasi **Enkripsi Teks Pro** berbasis CLI yang mengenkripsi dan mendekripsi teks, angka, atau simbol menggunakan algoritma **AES-256-bit** dengan mode **CBC (Cipher Block Chaining)**. Program menghasilkan key 256-bit secara acak dan menampilkan hasil enkripsi dalam format hexadecimal.

## ✨ Fitur

- 🔐 **Enkripsi AES-256-bit** — standar enkripsi tingkat militer
- 🔓 **Dekripsi otomatis** — langsung menampilkan teks asli setelah enkripsi
- 🔑 **Key generation** — 32-byte random key ditampilkan dalam hex
- 🧱 **CBC Mode** — Cipher Block Chaining dengan IV (Initialization Vector) acak
- 📦 **PKCS7 Padding** — otomatis pad/unpad data
- ♻️ Loop untuk enkripsi berulang
- 🛡️ **Auto Admin Privilege** — versi `enc1.py` dengan UAC elevation
- 💻 Tersedia sebagai `.exe`, installer MSI, dan Inno Setup

## 📁 Struktur Proyek

```
05 Enkripsi/
├── enc.py                 # Source code utama (tanpa admin)
├── enc1.py                # Source code dengan admin privilege
├── ecall.py               # Entry point alternatif (import dari enc)
├── enc.spec               # Konfigurasi PyInstaller (enc)
├── enc1.spec              # Konfigurasi PyInstaller (enc1)
├── ENC.iss                # Script Inno Setup installer
├── ico.ico                # Icon aplikasi
├── build/                 # File build PyInstaller
├── dist/
│   ├── enc1.exe           # Executable standalone
│   ├── setup.exe          # Installer Inno Setup
│   ├── setup x64.msi      # Installer MSI 64-bit
│   ├── setup x86.msi      # Installer MSI 32-bit
│   └── setupe.zip         # Distribusi ZIP
└── __pycache__/           # Cache Python
```

## 🚀 Cara Menjalankan

### Prasyarat

```bash
pip install pycryptodome
```

### Opsi 1: Jalankan file Python

```bash
# Versi standar
python enc.py

# Versi dengan admin privilege
python enc1.py
```

### Opsi 2: Jalankan Executable

Buka `dist/enc1.exe` langsung.

### Opsi 3: Install via Installer

| Installer | Lokasi |
|-----------|--------|
| Inno Setup | `dist/setup.exe` |
| MSI 64-bit | `dist/setup x64.msi` |
| MSI 32-bit | `dist/setup x86.msi` |

### Opsi 4: Build ulang executable

```bash
pip install pyinstaller pycryptodome
pyinstaller enc1.spec
```

## 📸 Contoh Penggunaan

```
Aplikasi Enkripsi teks ini menggunakan 256-bit
Yogi Ario :)

Masukkan teks, angka, atau simbol yang diinginkan
Generated Key: 4a7b3c8d9e...f2a1b0c3d4e5f6a7b8c9d0e1f2a3b4c5

Masukkan teks yang ingin dienkripsi: Hello World!
Teks terenkripsi: a1b2c3d4e5f6...9a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d
Teks setelah didekripsi: Hello World!

Tekan 1 untuk memasukkan lagi atau tekan Enter untuk keluar:
```

## 🧠 Cara Kerja AES-256 CBC

```
┌──────────────┐
│  Plaintext   │  "Hello World!"
└──────┬───────┘
       ▼
┌──────────────┐
│ PKCS7 Padding│  Pad ke kelipatan 16 byte
└──────┬───────┘
       ▼
┌──────────────┐     ┌─────────┐
│  XOR with IV │◄────│ Random  │  IV (16 byte)
└──────┬───────┘     │   IV    │
       ▼             └─────────┘
┌──────────────┐     ┌─────────┐
│ AES Encrypt  │◄────│ 256-bit │  Key (32 byte)
│  (CBC Mode)  │     │   Key   │
└──────┬───────┘     └─────────┘
       ▼
┌──────────────┐
│  Ciphertext  │  IV + Encrypted (hex)
└──────────────┘
```

## 📝 Perbedaan Versi File

| File | Admin | Deskripsi |
|------|-------|-----------|
| `enc.py` | ❌ Tidak | Versi standar tanpa elevasi |
| `enc1.py` | ✅ Ya | Versi dengan auto Run as Administrator |
| `ecall.py` | — | Entry point alternatif (import dari `enc.py`) |

## 🛠️ Teknologi

| Komponen | Detail |
|----------|--------|
| Bahasa | Python 3.x |
| Library | `PyCryptodome` (AES, CBC, Padding) |
| Algoritma | AES-256-bit, CBC Mode, PKCS7 Padding |
| Key Size | 256-bit (32 bytes) |
| IV Size | 128-bit (16 bytes, auto-generated) |
| Build Tool | PyInstaller |
| Installer | Inno Setup, MSI |
| Platform | Windows |

## 👤 Author & Kontak

**Yogi Ario Pratama**

Jika Anda memiliki pertanyaan seputar kode ini atau ingin berdiskusi, silakan hubungi saya melalui WhatsApp:
📱 **[Chat via WhatsApp (wa.me/6281358113087)](https://wa.me/6281358113087)**

---

### 💖 Donasi
Dukungan Anda sangat berarti agar saya dapat terus semangat belajar dan mengembangkan proyek-proyek open-source lainnya. Jika berkenan memberikan donasi/apresiasi, Anda dapat menyalurkannya melalui:

💳 **Bank Seabank**
- No Rekening: **901497113744**
- Atas Nama: **Yogi Ario Pratama**

<div align="center">
  <br>
  <em>Terima kasih atas kunjungannya. Proyek Mata Kuliah — Semester 1 — Teknik Informatika UNP</em>
</div>
