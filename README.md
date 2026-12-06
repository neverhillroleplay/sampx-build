# Build sampx.asi via GitHub Actions

Repo ini cuma berisi workflow. Saat dijalankan, GitHub akan:

1. checkout source `AufaaaQ/sampx-plugins` dan `DK22Pac/plugin-sdk`,
2. build `Plugin.lib` (Release, Win32),
3. build `sampx.asi` (Release, Win32),
4. mengunggah `sampx.asi` sebagai artifact.

Tidak perlu install Visual Studio / CMake di PC.

## Cara pakai

1. Buat repository baru di GitHub, misalnya `sampx-build` (public atau private).
2. Upload seluruh isi folder ini (termasuk folder `.github`) ke repo tersebut.
   Bisa lewat web GitHub: **Add file -> Upload files**, lalu drag folder `.github`
   dan `README.md`, commit ke branch `main`.
3. Buka tab **Actions** repo, pilih **Build sampx.asi**, klik **Run workflow**
   pada branch `main`.
4. Tunggu sampai hijau (sekitar 5-15 menit).
5. Buka hasil run, download artifact **sampx-asi**, extract isinya:
   `sampx.asi`.

## Install di client

1. Pastikan GTA San Andreas versi **1.0 US** dan sudah ada ASI loader
   (biasanya `d3d9.dll` / `samp.dll` sudah sepaket dengan modpack).
2. Copy `sampx.asi` ke folder GTA San Andreas (satu folder dengan `gta_sa.exe`).
3. Masuk server Neverhill. Asset custom akan di-download otomatis ke folder
   `sampx_cache`. Log ada di `sampx.log`.

Player yang tidak memasang `sampx.asi` tetap melihat model asli
(Banshee / BF Injection / Patriot), jadi tidak ada yang rusak.

## Kalau build gagal

Kirimkan log step yang merah. Kemungkinan besar cuma perlu ganti runner
`windows-2025-vs2026` atau target project plugin-sdk, bukan masalah di
gamemode Neverhill.
