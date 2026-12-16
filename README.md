# SettingMikrotikIndonesia Task Manager

Task Manager modern untuk Windows dengan brand **SettingMikrotikIndonesia**
([settingmikrotikindonesia.com](https://settingmikrotikindonesia.com)) —
daftar proses, performa CPU/RAM/GPU/disk/jaringan, suhu & clock CPU lewat
kernel sensor, privileged service, dan pengganti Task Manager bawaan
(Ctrl+Shift+Esc).

## Tentang build ini

- Nama produk, judul jendela, ikon, dan teks UI: SettingMikrotikIndonesia.
- **Auto-update dimatikan total** di kode: aplikasi tidak pernah memeriksa
  atau mengunduh update dari mana pun.
- Semua link di aplikasi mengarah ke
  [github.com/mandelaxx/settingmikrotikindonesia-task-manager](https://github.com/mandelaxx/settingmikrotikindonesia-task-manager)
  atau [settingmikrotikindonesia.com](https://settingmikrotikindonesia.com).
- Identifier aplikasi dan nama internal service dipertahankan dari upstream
  demi kompatibilitas settings dan otorisasi privileged service.

## Build dari source

Butuh Rust stable (MSVC), Visual Studio Build Tools (workload C++), Node.js,
dan pnpm (via corepack).

```powershell
node scripts/build.mjs          # release penuh (LTO)
node scripts/build.mjs --quick  # build cepat untuk pengembangan
```

Hasil: `target/release/argus.exe` (atau `target/quick/argus.exe`).

## Atribusi & lisensi

Proyek ini adalah turunan (fork) dari **Argus** karya Ray-lea dan para
kontributornya, versi 0.8.0, yang dirilis di bawah lisensi **AGPL-3.0**.
Seluruh hak cipta kode upstream tetap milik penulis aslinya; modifikasi
branding dan penonaktifan updater oleh SettingMikrotikIndonesia dirilis di
bawah lisensi yang sama. Lihat file `LICENSE` untuk teks lisensi lengkap.

Driver sensor kernel memakai PawnIO (proyek pihak ketiga, lisensi terpisah).
