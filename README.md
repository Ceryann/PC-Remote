<div align="center">

# 🖥️ PC Remote

### Ubah HP Android jadi **touchpad**, **keyboard**, dan **gamepad PS4** untuk laptop Windows.
Tanpa aplikasi, tanpa kabel, tanpa internet. Cukup **scan QR** dan langsung jalan.

[![Bahasa Indonesia](https://img.shields.io/badge/Bahasa%20Indonesia-0969da?style=for-the-badge)](README.md)
[![English](https://img.shields.io/badge/English-6e7781?style=for-the-badge)](README.en.md)

[![Rilis terbaru](https://img.shields.io/github/v/release/Ceryann/PC-Remote?style=flat-square&color=3ddc84&label=rilis)](https://github.com/Ceryann/PC-Remote/releases/latest)
[![Unduhan](https://img.shields.io/github/downloads/Ceryann/PC-Remote/total?style=flat-square&color=5aa2ff&label=unduhan)](https://github.com/Ceryann/PC-Remote/releases)
[![Build](https://img.shields.io/github/actions/workflow/status/Ceryann/PC-Remote/build.yml?style=flat-square&label=build)](https://github.com/Ceryann/PC-Remote/actions)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white)
[![Lisensi MIT](https://img.shields.io/badge/lisensi-MIT-ffb020?style=flat-square)](LICENSE)

<br>

[**📥 Unduh PCRemote.exe**](https://github.com/Ceryann/PC-Remote/releases/latest/download/PCRemote.exe)

<sub>Windows 10/11 64-bit · tanpa instalasi · klik dua kali, lalu scan QR</sub>

<br>

[Fitur](#-fitur) · [Unduh](#-unduh) · [Mulai cepat](#-mulai-cepat) · [Panduan](#-panduan-dan-fitur) · [Keamanan](#-apakah-ini-aman) · [Masalah?](#-pemecahan-masalah) · [Pengembang](#-untuk-pengembang)

</div>

---

## ✨ Fitur

| | |
|---|---|
| 📱 **Tanpa APK** | Tidak ada aplikasi di HP. Pairing cukup scan QR, lalu buka di browser. |
| 👆 **Touchpad 1 sampai 4 jari** | Klik, drag, scroll, zoom, pindah tab, pindah jendela, sampai tampilkan desktop. |
| ⌨️ **Keyboard lengkap** | Ketik pakai keyboard HP, plus tombol laptop seperti Ctrl, Alt, F1 sampai F12, dan panah. |
| 🎮 **Controller PS4 virtual** | Dikenali Windows sebagai DualShock 4, dengan analog dinamis, getaran, dan tata letak yang bisa diatur (preset). |
| 🔊 **Volume dan kecerahan** | Bar geser seperti panel volume Windows. |
| 👥 **Dua HP sekaligus** | Player 1 dan Player 2, masing-masing punya controller sendiri. |
| 📡 **Offline** | Semuanya lewat Wi-Fi atau jaringan lokal, tanpa internet. |
| 🇮🇩 **Antarmuka Indonesia** | Semua label dalam bahasa Indonesia. |

### Cara kerjanya

```mermaid
flowchart LR
    HP["📱 HP Android<br/>(browser)"] -- "WebSocket + token<br/>Wi-Fi lokal" --> PC["💻 PCRemote.exe<br/>(Windows)"]
    PC --> M["🖱️ Mouse dan keyboard"]
    PC --> G["🎮 DualShock 4 virtual<br/>(ViGEmBus)"]
    PC --> S["🔊 Volume dan kecerahan"]
```

---

## 📥 Unduh

| Komponen | Link | Keterangan |
|---|---|---|
| **PCRemote.exe** (versi terbaru) | [⬇️ Unduh PCRemote.exe](https://github.com/Ceryann/PC-Remote/releases/latest/download/PCRemote.exe) | **Wajib.** Windows 10/11 64-bit. Tanpa instalasi, cukup klik dua kali. |
| **Driver ViGEmBus** | [⬇️ Unduh ViGEmBus 1.22.0](https://github.com/nefarius/ViGEmBus/releases/download/v1.22.0/ViGEmBus_1.22.0_x64_x86_arm64.exe) | Hanya untuk tab **Controller**. Pasang sekali saja. Touchpad dan keyboard tidak membutuhkannya. |

Semua versi ada di halaman [Releases](https://github.com/Ceryann/PC-Remote/releases). Halaman resmi driver: [ViGEmBus Releases](https://github.com/nefarius/ViGEmBus/releases).

> [!NOTE]
> Windows SmartScreen bisa menampilkan peringatan "tidak dikenal" untuk file .exe baru. Pilih **More info**, lalu **Run anyway**.

---

## 🚀 Mulai cepat

> [!IMPORTANT]
> Jalankan PCRemote.exe dengan **Run as administrator**. Tanpa hak administrator, Windows memblokir input ke game, Task Manager, dan jendela lain yang berjalan sebagai administrator, sehingga touchpad dan keyboard tidak berfungsi di sana.
>
> 💡 **Tips:** agar tidak perlu klik kanan setiap kali, klik kanan file, pilih **Properties**, buka tab **Compatibility**, centang **Run this program as an administrator**, lalu **OK**.

**1️⃣ Jalankan.** Unduh **PCRemote.exe**, lalu **klik kanan, Run as administrator** (jawab **Yes** di pop-up UAC). Jendela hitam akan menampilkan **QR code**.

**2️⃣ Izinkan Firewall.** Kalau muncul jendela Windows Firewall, centang **Private networks** lalu **Allow access**.

**3️⃣ Satu jaringan.** Pastikan HP dan laptop ada di **Wi-Fi atau router yang sama**.

**4️⃣ Scan.** Scan QR dengan kamera HP, lalu buka link-nya di browser.

**5️⃣ Siap!** Kalau di bagian atas halaman muncul **Connected** (titik hijau), kamu siap memakainya. 🎉

> [!TIP]
> Jendela hitam harus tetap terbuka selama dipakai. Menutupnya menghentikan server. Alamat dan token berubah setiap server dijalankan ulang, jadi **scan QR lagi** setelah menjalankan ulang.

---

## 📖 Panduan dan fitur

### 👆 Touchpad dan keyboard

Halaman **Touchpad** berisi area touchpad yang besar di atas. Di bawahnya ada kotak ketik (keyboard HP) dan tombol-tombol penting. Geser ke bawah (di area tombol) untuk tombol yang jarang dipakai.

| Jari | Gestur | Aksi |
|:---:|---|---|
| ☝️ | Geser | Gerakkan kursor |
| ☝️ | Tap | Klik kiri |
| ☝️ | Tahan, lalu geser | Drag and drop |
| ✌️ | Tap | Klik kanan |
| ✌️ | Geser | Scroll (atas-bawah dan kiri-kanan) |
| ✌️ | Pinch | Zoom (Ctrl + scroll) |
| 🎡 | Roda scroll (strip di sisi kanan touchpad) | Geser naik/turun = scroll seperti roda mouse, tap = klik tengah |
| 3️⃣ | Tap | Klik tengah |
| 3️⃣ | Geser kiri / kanan | Pindah tab browser (berikutnya / sebelumnya, Ctrl+Tab) |
| 3️⃣ | Geser atas / bawah | Task View / Tampilkan desktop |
| 4️⃣ | Tap | Tampilkan desktop (Win+D) |
| 4️⃣ | Geser kiri / kanan | Pindah jendela (Alt+Tab / Alt+Shift+Tab) |
| 4️⃣ | Geser atas / bawah | Task View / Tampilkan desktop |

> [!NOTE]
> Sebagian merek HP memakai geser 3 jari ke bawah untuk screenshot, dan sistem Android mengambil gestur itu lebih dulu dari browser. Kalau layar HP-mu malah tangkapan layar, matikan gestur tersebut di pengaturan HP (biasanya di Pengaturan, Gestur atau Gerakan, lalu screenshot 3 jari).

#### Keyboard (di bawah touchpad, halaman yang sama)

- Ketuk kotak teks, lalu ketik dengan **keyboard bawaan HP**. Teks langsung muncul di laptop. **Enter** mengirim baris baru dan mengosongkan kotak.
- Di bawah kotak ada tombol penting: **Ctrl, Alt, Shift, Win** (tap untuk mengaktifkan, otomatis lepas setelah dipakai), **Esc, Tab, Start, Backspace, Del, Enter**, panah, serta **◀ Tab** dan **Tab ▶** untuk pindah tab browser.
- Geser ke bawah untuk tombol lainnya: **Home, End, PgUp, PgDn, PrtSc, Ins, F1 sampai F12**, **Alt+Tab**, **Task View**, dan pindah virtual desktop.
- Tombol Backspace, Del, panah, PgUp, dan PgDn **berulang otomatis** kalau ditahan.
- Karakter yang didukung hanya ASCII (tanpa emoji atau huruf beraksen).

**Kombinasi tombol:** aktifkan modifier lalu tekan tombol berikutnya.

| Kombinasi | Caranya |
|---|---|
| **Alt+Tab** | Tap **Alt**, lalu **Tab** |
| **Ctrl+C** | Tap **Ctrl**, lalu ketik huruf **c** di keyboard HP |

### 🎮 Controller

- Laptop mengenali HP sebagai **Wireless Controller (DualShock 4)**. Butuh driver ViGEmBus.
- Tombol lengkap: ✕ ○ □ △, L1/R1, L2/R2 (analog), L3/R3, Share, Options, PS, **Touchpad** (hanya klik seperti menekan touchpad DualShock 4, area sentuhnya tidak aktif), dan D-Pad.
- **Analog dinamis:** sentuh area kosong di separuh kiri layar untuk analog kiri, atau separuh kanan untuk analog kanan. Lingkaran analog muncul di titik sentuhmu, seperti game mobile. Bisa diganti ke analog tetap.
- **L2/R2** terkirim penuh saat ditekan. Geser jari ke atas sambil menahan untuk mengurangi nilainya.
- **Getaran** tombol bisa diatur di Pengaturan.
- Layar otomatis masuk fullscreen dan landscape saat membuka tab Controller.

<details>
<summary><b>🧩 Atur tata letak dan preset</b> (tombol <i>Atur tata letak</i> di bagian bawah layar Controller)</summary>

<br>

- **Seret** tombol ke posisi yang kamu mau.
- **Sentuh** sebuah tombol sampai terpilih (garis biru), lalu pakai **Tombol +/-** untuk mengubah ukuran tombol itu saja. **Semua +/-** mengubah ukuran semua tombol.
- **Preset:** simpan beberapa tata letak (Preset 1, Preset 2, dan seterusnya). **+ Preset** membuat preset baru dari salinan yang sedang aktif (maksimal 8). **Hapus preset** menghapus yang aktif.
- **Reset** mengembalikan preset yang aktif ke tata letak bawaan.
- **Analog: Dinamis/Tetap** untuk mengganti mode analog.

</details>

### 🔊 Sistem

- Volume dan kecerahan memakai **bar geser** seperti panel volume Windows: ikon di kiri, tombol **-** dan **+** di sisi bar (tiap ketukan 2%, tahan untuk mengulang), dan angka persen di kanan.
- **Volume:** ketuk **ikon speaker** untuk Mute / Unmute. Volume dibaca dan diatur lewat Windows Core Audio (dijalankan lewat PowerShell di balik layar). Kalau gagal, bar dinonaktifkan dan tombol -/+ memakai tombol volume bawaan Windows.
- **Kecerahan layar:** bar yang sama (5% sampai 100%). Hanya untuk layar bawaan laptop. Monitor eksternal dan PC desktop biasanya tidak didukung.

### 🔧 Pengaturan

Sensitivitas kursor, kecepatan scroll, deadzone analog, ukuran semua tombol controller, durasi getaran (0 = mati), dan arah roda scroll (seperti mouse atau seperti layar sentuh). Semua disimpan di HP dan bertahan antar sesi.

### 👥 Dua HP sekaligus

- Maksimal **2 HP** tersambung bersamaan, keduanya memakai QR yang sama.
- Setiap HP mendapat controller virtual sendiri: **Player 1** dan **Player 2** (tampil di status, misalnya `Connected · P2 · 12 ms`).
- Mouse dan keyboard dipakai bersama. HP ketiga yang tersambung menggantikan HP yang paling lama.

### 🟢 Status koneksi

Di bagian atas halaman:

| Status | Arti |
|---|---|
| 🟢 **Connected** | Tersambung, beserta angka latensi dalam ms |
| 🟡 **Reconnecting** | Menyambung ulang otomatis kalau Wi-Fi sempat putus |
| 🔴 **Disconnected** | Terputus (misalnya token ditolak atau digantikan HP ketiga) |

---

## 📶 Menyambungkan HP

HP dan laptop harus ada di jaringan lokal yang sama. Pilih salah satu:

| Cara | Keterangan |
|---|---|
| 🏠 **Router yang sama** | Paling umum. Sebaiknya pakai band **5 GHz**. |
| 📱 **Hotspot HP** | Laptop menyambung ke hotspot HP. Tidak butuh kuota. Atur hotspot ke 5 GHz. |
| 💻 **Mobile Hotspot Windows** | HP menyambung ke hotspot laptop. |
| 🔌 **USB debugging** (opsional, tanpa Wi-Fi) | Colok kabel, aktifkan USB debugging di HP, jalankan `adb reverse tcp:8765 tcp:8765` (perlu Android Platform-Tools), lalu buka `http://localhost:8765/?token=...` di browser HP dengan token yang dicetak server. |

> [!NOTE]
> Bluetooth tidak didukung: browser HP tidak bisa berperan sebagai mouse, keyboard, atau gamepad Bluetooth.

Keamanan: setiap sesi memakai token acak di URL, dan request tanpa token yang benar ditolak. Program hanya berjalan di jaringan lokal dan tidak membuka koneksi ke internet.

---

## 🔒 Apakah ini aman?

PCRemote.exe bisa mengendalikan mouse dan keyboard laptopmu, jadi wajar kalau kamu ingin memastikannya aman dulu. Berikut faktanya:

| | |
|---|---|
| 🔓 **Open source** | Seluruh kode ada di repo ini (`server.py` dan `index.html`) dan bisa kamu baca sendiri. Tidak ada bagian yang disembunyikan. |
| 🏗️ **Dibangun dari kode itu** | `PCRemote.exe` di setiap rilis dibangun otomatis oleh GitHub Actions dari kode di repo ini. Prosesnya bisa kamu lihat di tab **Actions** dan di file [`.github/workflows/build.yml`](.github/workflows/build.yml). |
| 🚫 **Tanpa internet, akun, dan pelacakan** | Program hanya melayani HP di jaringan lokal. Tidak ada telemetri, iklan, atau pengiriman data ke luar. Pengaturanmu disimpan di browser HP-mu sendiri. |
| 🔑 **Akses dikunci token** | Setiap kali dijalankan, program membuat token acak yang baru. Hanya HP yang membuka link atau QR dengan token itu yang diterima. |

<details>
<summary><b>❓ Kenapa Windows atau antivirus memberi peringatan?</b></summary>

<br>

File `.exe` baru yang belum dikenal Windows sering memicu SmartScreen. Program yang dibungkus dengan PyInstaller juga kadang ditandai antivirus secara keliru (*false positive*). Peringatan itu bukan bukti program berbahaya, tapi kamu berhak memeriksanya sendiri:

1. **Periksa hash file.** Setiap rilis menyertakan file `PCRemote.exe.sha256`. Di PowerShell, jalankan:
   ```powershell
   Get-FileHash .\PCRemote.exe -Algorithm SHA256
   ```
   lalu pastikan hasilnya sama dengan isi file `.sha256` itu.
2. **Unggah ke [VirusTotal](https://www.virustotal.com)** untuk dipindai oleh banyak antivirus sekaligus.
3. **Atau jalankan dari kode sumber** tanpa `.exe` sama sekali (lihat bagian [Untuk pengembang](#-untuk-pengembang)).

</details>

<details>
<summary><b>❓ Kenapa harus Run as administrator?</b></summary>

<br>

Windows hanya mengizinkan program ber-hak administrator mengirim input ke game, Task Manager, dan jendela lain yang juga berjalan sebagai administrator. Program ini tidak memakai hak itu untuk hal lain.

</details>

### ⚠️ Batasan yang perlu kamu tahu

> [!WARNING]
> - **Sambungan tidak dienkripsi.** HP dan laptop berkomunikasi lewat HTTP/WebSocket biasa. Pakai hanya di jaringan yang kamu percaya, seperti Wi-Fi rumah atau hotspot sendiri. **Jangan dipakai di Wi-Fi publik**, karena orang di jaringan yang sama bisa mengintip token. Izinkan Firewall hanya untuk **Private networks**.
> - **Jangan bagikan link atau QR-nya.** Isinya token. Siapa pun yang memilikinya selama program berjalan bisa mengendalikan laptopmu. Tutup PCRemote.exe kalau sedang tidak dipakai.
> - **Hak administrator.** Karena program dijalankan sebagai administrator, input yang dikirim punya hak yang sama. Satu alasan lagi untuk menutupnya setelah selesai.
> - **Driver ViGEmBus** dibuat pihak ketiga ([nefarius/ViGEmBus](https://github.com/nefarius/ViGEmBus), open source) dan hanya dibutuhkan untuk tab **Controller**. Kalau tidak memakai Controller, tidak perlu dipasang.

Menemukan masalah keamanan? Laporkan lewat tab [**Issues**](https://github.com/Ceryann/PC-Remote/issues) di repo ini.

---

## 🩹 Pemecahan masalah

| Masalah | Solusi |
|---|---|
| 📵 **QR tidak terbuka atau HP tidak bisa terhubung** | Pastikan satu jaringan. Izinkan di Firewall (centang Private). Wi-Fi tamu sering memisahkan perangkat, jadi pakai jaringan utama atau hotspot. Server juga mencetak alamat alternatif di jendela hitam. |
| 🚫 **Input tidak jalan di game, Task Manager, atau jendela lain** | Pastikan **PCRemote.exe dijalankan sebagai Administrator** (klik kanan, Run as administrator). Pop-up UAC tidak bisa dikontrol program mana pun, jawab langsung di laptop. Game dengan anti-cheat sering memblokir input mouse dan keyboard, jadi pakai tab Controller. |
| 🎮 **Controller tidak terdeteksi** | Pasang **ViGEmBus**, lalu jalankan ulang PCRemote.exe. Cek di Windows **Set up USB game controllers** apakah muncul Wireless Controller. |
| 🐌 **Kadang lag atau delay** | Perhatikan angka ms di atas. Pakai 5 GHz, matikan hemat baterai di HP, colok charger laptop, dan jauhkan dari unduhan besar di jaringan yang sama. |
| 🔅 **Kecerahan tidak berubah** | Fitur ini hanya untuk layar bawaan laptop. Pastikan PCRemote.exe dijalankan sebagai Administrator. |
| 🔤 **Teks tidak muncul** | Hanya karakter ASCII yang didukung. |

---

## 💻 Untuk pengembang

Server memakai **Python** (FastAPI, uvicorn, pyautogui, vgamepad) dan klien berupa **satu halaman web tanpa dependensi eksternal**.

| File | Fungsi |
|---|---|
| `server.py` | Server WebSocket, QR, token, kontrol mouse/keyboard, controller, volume, kecerahan |
| `index.html` | Halaman kontrol di HP |
| `requirements.txt` | Dependensi Python |
| `.github/workflows/build.yml` | Build `PCRemote.exe` lewat GitHub Actions |
| `README.md` / `README.en.md` | Dokumentasi (Indonesia / English) |

### Jalankan dari kode

```bash
pip install -r requirements.txt
python server.py
```

Variabel lingkungan opsional:

| Variabel | Fungsi | Default |
|---|---|---|
| `PORT` | Port server | `8765` |
| `HOST_IP` | Memaksa IP yang dipakai di QR | otomatis |

### Build dan rilis

- Setiap push ke `main` membuat build dan menyimpannya sebagai *artifact* di tab Actions.
- Untuk merilis versi baru: buka **Releases**, **Draft a new release**, buat tag baru (misalnya `v1.1.0`), lalu **Publish release**. Dalam beberapa menit `PCRemote.exe` otomatis terlampir di release itu, dan link **Unduh** di atas langsung menunjuk ke versi terbaru.
- Workflow memasang `vgamepad` dengan menyalin paketnya karena `pip install vgamepad` macet di komputer build GitHub.

---

## 📜 Batasan

- Hanya Windows 10/11 (64-bit) dan klien Android.
- Tanpa streaming layar, tanpa akses lewat internet, tanpa umpan balik getar dari game ke HP, dan tanpa gyro.

## 📄 Lisensi

Dirilis di bawah [Lisensi MIT](LICENSE). Hak cipta © 2026 Caesaryan.

<div align="center">

<br>

Kalau PC Remote berguna buatmu, kasih ⭐ di repo ini ya!

</div>
