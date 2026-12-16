<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:b91c1c,100:0f172a&height=180&section=header&text=SMI%20Task%20Manager&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=SettingMikrotikIndonesia%20%C2%B7%20Task%20Manager%20modern%20%C2%B7%20Rust&descAlignY=58&descSize=16" width="100%"/>

### ⚡ Task Manager modern berbrand **SettingMikrotikIndonesia** — dibangun ulang dari source oleh **Muhammad Mandela**

**[settingmikrotikindonesia.com](https://settingmikrotikindonesia.com)** — Jasa Setting MikroTik & Jaringan Remote

[![Rust](https://img.shields.io/badge/Rust-native-DEA584?style=for-the-badge&logo=rust&logoColor=black)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Windows-10_22H2%2B_%C2%B7_11-0078d4?style=for-the-badge&logo=windows&logoColor=white)](#-cara-install)
[![Lisensi](https://img.shields.io/badge/Lisensi-AGPL--3.0-15803d?style=for-the-badge)](#-lisensi--atribusi)
[![Updater](https://img.shields.io/badge/updater-dibuang_total-b91c1c?style=for-the-badge)](#-privasi--keamanan)
[![Telemetri](https://img.shields.io/badge/telemetri-nol-0f172a?style=for-the-badge)](#-privasi--keamanan)

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=900&color=B91C1C&center=true&vCenter=true&width=760&lines=Pengganti+Task+Manager+bawaan+sepenuhnya;CPU+per-core+%C2%B7+suhu+%C2%B7+power+real-time;Process+tree+%C2%B7+search+%C2%B7+batch+operations;Tanpa+updater+%C2%B7+tanpa+telemetri+%C2%B7+tanpa+telepon+ke+rumah" alt="SMI Task Manager highlights"/>

<a href="https://wa.me/6285156228106?text=Halo%2C%20saya%20mau%20order%20jasa%20setting%20MikroTik%20dari%20settingmikrotikindonesia.com">
<img src="https://img.shields.io/badge/%F0%9F%92%AC_Chat_WhatsApp-Order_Jasa_Setting_MikroTik-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Chat WhatsApp"/>
</a>
<a href="https://settingmikrotikindonesia.com">
<img src="https://img.shields.io/badge/%F0%9F%8C%90_settingmikrotikindonesia.com-Kunjungi_Website-0f172a?style=for-the-badge" alt="Website"/>
</a>

**Garansi 30 hari · Coba dulu 24 jam tanpa DP · Pengerjaan remote 1–3 jam**

</div>

<div align="center">

![GitHub stars](https://img.shields.io/github/stars/mandelaxx/settingmikrotikindonesia-task-manager?style=for-the-badge&color=b91c1c)
![GitHub forks](https://img.shields.io/github/forks/mandelaxx/settingmikrotikindonesia-task-manager?style=for-the-badge&color=0f172a)
![GitHub last commit](https://img.shields.io/github/last-commit/mandelaxx/settingmikrotikindonesia-task-manager?style=for-the-badge&color=15803d)
![GitHub repo size](https://img.shields.io/github/repo-size/mandelaxx/settingmikrotikindonesia-task-manager?style=for-the-badge&color=1e40af)

</div>

---

## 📖 Daftar Isi

- [Apa ini?](#-apa-ini)
- [Fitur lengkap](#-fitur-lengkap)
- [SMI Task Manager vs Task Manager bawaan](#️-smi-task-manager-vs-task-manager-bawaan)
- [Screenshot](#-screenshot)
- [Cara install](#-cara-install)
- [Build dari source](#️-build-dari-source)
- [Privasi & keamanan](#-privasi--keamanan)
- [FAQ](#-faq)
- [Butuh jasa setting MikroTik?](#-butuh-jasa-setting-mikrotik)
- [Lisensi & atribusi](#-lisensi--atribusi)

---

> [!IMPORTANT]
> **SettingMikrotikIndonesia Task Manager** adalah build branding penuh SMI: nama, judul jendela, ikon, dan teks aplikasi semuanya SettingMikrotikIndonesia. **Updater dibuang dari kode** — aplikasi ini tidak pernah memeriksa, mengunduh, atau memanggil update ke mana pun. Semua tautan di dalam aplikasi mengarah ke [settingmikrotikindonesia.com](https://settingmikrotikindonesia.com) dan [github.com/mandelaxx](https://github.com/mandelaxx).

## 🚀 Apa ini?

**SMI Task Manager** (`smi-taskmanager.exe`) adalah Task Manager modern untuk Windows yang dibangun ulang dari source terbuka dan di-brand penuh sebagai produk **SettingMikrotikIndonesia** oleh **Muhammad Mandela**, pemilik jasa setting MikroTik [settingmikrotikindonesia.com](https://settingmikrotikindonesia.com).

Task Manager bawaan Windows berhenti berkembang: tidak ada suhu CPU, tidak ada power draw, tidak ada riwayat, pencarian seadanya. SMI Task Manager menggantikannya **sepenuhnya** — `Ctrl+Shift+Esc` langsung membuka aplikasi ini — dengan data yang benar-benar dibutuhkan saat mendiagnosis laptop/PC yang lemot, panas, atau boros baterai.

- 🖥️ **Pengganti Task Manager bawaan** — satu klik di Settings → Permissions, `Ctrl+Shift+Esc` dan klik kanan taskbar membuka SMI Task Manager.
- 🌡️ **Sensor kernel asli** — suhu CPU, clock per-core, dan power draw (watt) dibaca langsung, bukan tebakan.
- 📈 **Riwayat 30 hari** — lihat pola CPU/memori/disk/jaringan jauh ke belakang, bukan cuma detik ini.
- 🔒 **Diam total** — tanpa telemetri, tanpa updater, tanpa koneksi keluar. Aplikasi ini tidak menelepon ke rumah.

## ✨ Fitur lengkap

### 🗂️ Processes

| Fitur | Keterangan |
|---|---|
| 🌲 **Process tree** | Hierarki induk-anak proses, expand/collapse, tahu siapa menelurkan siapa |
| 🔎 **Search instan** | Cari nama, PID, path, atau service — `Ctrl+F`, hasil seketika |
| ✅ **Batch operations** | Pilih banyak proses sekaligus: end task, suspend/resume, set priority, set affinity |
| 📌 **Detail per proses** | Path, command line, user, handle, thread, working set, I/O read/write |
| 🔐 **File-lock finder** | Cari proses yang mengunci file/folder yang tidak bisa dihapus |

### 📊 Performance

| Fitur | Keterangan |
|---|---|
| 🧠 **CPU per-core** | Grafik tiap core + frekuensi efektif real-time |
| 🌡️ **Suhu & power CPU** | Temperatur paket dan watt (RAPL) lewat sensor kernel PawnIO |
| 💾 **Memory** | Pemakaian, cached, paged/non-paged pool, commit |
| 💿 **Disk** | Throughput read/write per disk + kesehatan S.M.A.R.T. |
| 🎮 **GPU** | Utilisasi, suhu, power, dan VRAM per GPU |
| 🌐 **Network** | Throughput per adapter, alamat IP, kecepatan link |

### 🛠️ Services, Startup & Connections

| Fitur | Keterangan |
|---|---|
| ⚙️ **Services** | Daftar service Windows: status, start type, start/stop/restart |
| 🚀 **Startup** | Aplikasi yang jalan saat login — aktif/nonaktif satu klik |
| 🔌 **Connections & ports** | Koneksi TCP/UDP aktif per proses: alamat lokal/remote, port, state |
| 🕘 **History** | Rekaman metrik sampai 30 hari untuk forensik "kenapa kemarin lemot" |
| 🧩 **Components** | Inventaris hardware: CPU, RAM, storage, GPU, Wi-Fi, baterai |

### 🎨 Tampilan & kenyamanan

| Fitur | Keterangan |
|---|---|
| ☀️ **Tema terang & gelap** | Mengikuti sistem atau dipaksa salah satu |
| 📌 **Taskbar monitor** | Mini-grafik CPU/memori/jaringan hidup di taskbar |
| 🖥️ **Desktop monitor** | Widget metrik melayang di desktop, bisa diatur isinya |
| 🔔 **Tray icon hidup** | Ikon tray berubah mengikuti beban CPU |
| ⌨️ **Hotkey global** | `Ctrl+Alt+Esc` memanggil aplikasi dari mana pun |
| 🌍 **14 bahasa UI** | Antarmuka multi-bahasa bawaan |

## ⚔️ SMI Task Manager vs Task Manager bawaan

| Kemampuan | SMI Task Manager | Bawaan Windows |
|---|:---:|:---:|
| Suhu CPU real-time | ✅ | ❌ |
| Power draw CPU (watt) | ✅ | ❌ |
| Clock per-core | ✅ | ⚠️ sebagian |
| Riwayat metrik 30 hari | ✅ | ❌ |
| Process tree + batch operations | ✅ | ❌ |
| File-lock finder | ✅ | ❌ |
| Port & koneksi per proses | ✅ | ❌ |
| Kesehatan disk S.M.A.R.T. | ✅ | ❌ |
| Taskbar/desktop monitor | ✅ | ❌ |
| Menggantikan `Ctrl+Shift+Esc` | ✅ dirinya sendiri | — |
| Telemetri / updater yang menelepon keluar | ❌ tidak ada | ⚠️ ada |

## 📸 Screenshot

<div align="center">

<img src="docs/images/screenshot.png" alt="SettingMikrotikIndonesia Task Manager" width="100%"/>

*Daftar proses dengan brand SettingMikrotikIndonesia, badge Administrator, tema terang.*

</div>

## 📥 Cara install

> [!NOTE]
> Butuh Windows 10 22H2+ atau Windows 11 (x64/ARM64) dan GPU DirectX 11. Hak administrator diperlukan untuk privileged service dan sensor kernel.

1. **Build dari source** (lihat di bawah) atau gunakan binary hasil build `smi-taskmanager.exe`.
2. Jalankan aplikasi, selesaikan wizard sambutan.
3. Buka **Settings → Permissions**, lalu aktifkan berurutan:
   - **Privileged service** — agar data proses sistem terbaca penuh.
   - **Kernel sensors** — memasang driver sensor PawnIO untuk suhu/power CPU.
   - **Replace Task Manager → Enable replacement** — `Ctrl+Shift+Esc` kini membuka SMI Task Manager.
4. Opsional: aktifkan **taskbar monitor** dan **autostart** agar selalu siap di tray.

## 🛠️ Build dari source

Prasyarat: [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/) workload C++, [Rust](https://www.rust-lang.org/tools/install) toolchain MSVC, Node.js, dan pnpm (via `corepack enable`).

```powershell
git clone https://github.com/mandelaxx/settingmikrotikindonesia-task-manager.git
cd settingmikrotikindonesia-task-manager
rustup default stable-x86_64-pc-windows-msvc
node scripts/build.mjs --quick   # build cepat untuk uji
node scripts/build.mjs           # build release penuh
```

<details>
<summary><b>🔧 Detail build & arsitektur</b> — klik untuk membuka</summary>

<br>

- **Bahasa**: Rust native, UI GPUI — satu binary, tanpa runtime tambahan.
- **Privileged service**: service Windows terpisah yang mengotorisasi klien berdasarkan SID pemilik, memberi akses data proses sistem dan sensor tanpa menjalankan UI sebagai admin terus-menerus.
- **Sensor kernel**: driver [PawnIO](https://pawnio.eu) membaca MSR suhu/clock/power CPU. Tanpa driver ini aplikasi tetap jalan, hanya kolom suhu yang kosong.
- **Penggantian Task Manager**: memakai mekanisme Image File Execution Options (IFEO) resmi Windows dengan launcher khusus, lengkap dengan jalur pemulihan (`argus-taskmgr-recover`) bila suatu saat ingin kembali ke bawaan.
- **Updater**: jalur update dinonaktifkan di kode (pubkey dikosongkan + guard di fungsi cek update). Tidak ada endpoint update, tidak ada unduhan, tidak ada panggilan jaringan dari aplikasi.

```mermaid
flowchart LR
    A["🖥️ smi-taskmanager.exe<br/>UI Rust · GPUI"] --> B["🛡️ Privileged service<br/>otorisasi SID pemilik"]
    B --> C["🌡️ Driver sensor PawnIO<br/>suhu · clock · power"]
    A --> D["📊 Taskbar & desktop monitor"]
    A --> E["⌨️ Ctrl+Shift+Esc<br/>pengganti Task Manager"]
```

</details>

## 🔒 Privasi & keamanan

- 🚫 **Tanpa telemetri** — tidak ada data yang dikirim ke mana pun.
- 🚫 **Tanpa updater** — dibuang dari kode, bukan sekadar dimatikan di setting. Aplikasi tidak pernah memanggil update.
- 🔗 **Tautan bersih** — semua link di aplikasi menuju [settingmikrotikindonesia.com](https://settingmikrotikindonesia.com) dan [github.com/mandelaxx](https://github.com/mandelaxx).
- 🛡️ **Otorisasi ketat** — privileged service hanya melayani klien milik SID pemilik yang terdaftar.
- ↩️ **Bisa dibalikkan** — matikan "Replace Task Manager" di Settings dan Task Manager bawaan kembali seperti semula.

## ❓ FAQ

<details>
<summary><b>Apakah ini menggantikan Task Manager bawaan sepenuhnya?</b></summary>

<br>

Ya. Sesudah "Replace Task Manager" diaktifkan, `Ctrl+Shift+Esc`, klik kanan taskbar → Task Manager, dan `taskmgr.exe` semuanya membuka SMI Task Manager. Mematikannya mengembalikan perilaku bawaan.

</details>

<details>
<summary><b>Kenapa suhu CPU kosong?</b></summary>

<br>

Sensor kernel belum aktif. Buka Settings → Permissions → aktifkan privileged service lalu kernel sensors, dan setujui pemasangan driver PawnIO. Sesudah itu suhu, clock, dan watt CPU terbaca real-time.

</details>

<details>
<summary><b>Apakah aplikasi ini menghubungi internet?</b></summary>

<br>

Tidak. Updater dibuang dari kode dan tidak ada telemetri. Satu-satunya tautan keluar adalah link yang kamu klik sendiri di halaman About, menuju settingmikrotikindonesia.com dan github.com/mandelaxx.

</details>

<details>
<summary><b>Bagaimana cara update ke versi baru?</b></summary>

<br>

Tarik source terbaru dari repo ini dan build ulang, atau tunggu rilis berikutnya dari SettingMikrotikIndonesia. Sengaja tidak ada update otomatis — kamu yang memegang kendali penuh atas mesinmu.

</details>

## 💬 Butuh jasa setting MikroTik?

Di balik aplikasi ini ada **Muhammad Mandela** — jasa setting MikroTik & jaringan remote untuk ISP, RT/RW Net, kantor, dan rumahan di seluruh Indonesia.

<div align="center">

<a href="https://wa.me/6285156228106?text=Halo%2C%20saya%20mau%20order%20jasa%20setting%20MikroTik%20dari%20settingmikrotikindonesia.com">
<img src="https://img.shields.io/badge/%F0%9F%92%AC_Chat_WhatsApp-0851--5622--8106-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Chat WhatsApp"/>
</a>
<a href="https://settingmikrotikindonesia.com">
<img src="https://img.shields.io/badge/%F0%9F%8C%90_settingmikrotikindonesia.com-Kunjungi_Website-0f172a?style=for-the-badge" alt="Website"/>
</a>

**Garansi 30 hari · Coba dulu 24 jam tanpa DP · Pengerjaan remote 1–3 jam**

</div>

## 📜 Lisensi & atribusi

Proyek ini adalah karya turunan (*derivative work*) dari **Argus**, Task Manager open-source karya Ray-lea dan para kontributornya, yang dirilis di bawah lisensi **AGPL-3.0**. Terima kasih kepada para pembuat aslinya. 🙏

Sesuai kewajiban AGPL-3.0, seluruh source code modifikasi ini diterbitkan terbuka di repo ini di bawah lisensi yang sama. Lihat berkas [LICENSE](LICENSE) untuk teks lisensi lengkap.

Perubahan oleh SettingMikrotikIndonesia meliputi: branding penuh (nama, ikon, teks UI), penghapusan updater, dan pengalihan seluruh tautan ke settingmikrotikindonesia.com dan github.com/mandelaxx.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:b91c1c,100:0f172a&height=120&section=footer" width="100%"/>

**SettingMikrotikIndonesia** · [settingmikrotikindonesia.com](https://settingmikrotikindonesia.com) · [github.com/mandelaxx](https://github.com/mandelaxx)

</div>
