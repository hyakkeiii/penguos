# PenguOS 1.0

<p align="center">
  <img src="files/usr/share/backgrounds/penguos/logo.svg" alt="Logo PenguOS" width="160">
</p>

**PenguOS (PenguinLV999)** adalah distro Linux khusus pengembang game 2D, hasil remaster **Xubuntu 24.04 LTS** menggunakan **Cubic**. Lingkungan pengembangan berbasis **Godot Engine 4** sudah terpasang dan terkonfigurasi sejak login pertama, dengan tampilan dark mode minimalis yang tetap ringan.

## Sasaran pengguna

- Pengembang game indie 2D
- Mahasiswa multimedia
- Pemula yang belajar Godot Engine

## Spesifikasi

| Item | Keterangan |
|---|---|
| Distro dasar | Xubuntu 24.04.5 LTS |
| Desktop | XFCE |
| Alat remastering | Cubic |
| Arsitektur | amd64 |
| Bahasa dan zona waktu bawaan | Indonesia (`id_ID.UTF-8`), `Asia/Jakarta` |
| Spesifikasi uji | VirtualBox, RAM 4 GB, disk 30 GB |

## Fitur unggulan

1. **Ekosistem game 2D siap pakai.** Mesin game, editor pixel art, pengolah audio, dan penyunting kode sudah terpasang.
2. **Struktur proyek otomatis.** Saat login pertama, folder `~/GameDev` dibuat dari templat di `/etc/pengu/template`.
3. **Tampilan dark mode minimalis dan ringan.** Tema Arc-Dark, ikon Papirus-Dark, bayangan jendela dimatikan, serta pintasan keyboard ke aplikasi utama.

## Aplikasi

**Ditambahkan:** Godot Engine 4, Visual Studio Code, Krita, Pixelorama, Audacity, LMMS, Git, Git LFS, Tiled Map Editor, Inkscape, Fastfetch, FFmpeg, ImageMagick, tema Arc, ikon Papirus, font Inter dan Fira Code, zram-tools.

> Godot dan Pixelorama dipasang manual dari rilis resmi ke `/opt/godot` dan `/opt/pixelorama`, bukan dari repositori apt.

**Dihapus (tidak relevan dengan tema):** Gnumeric, AbiWord, Transmission, Pidgin, HexChat, Parole, Xfburn, GNOME Mines, GNOME Sudoku, SGT Puzzles, Catfish, Simple Scan, Onboard.

> Paket berstatus snap (misalnya Thunderbird dan Firefox) sengaja **tidak dihapus**. Lihat bagian [Keterbatasan](#keterbatasan-dan-masalah-yang-diketahui).

## Kustomisasi

### Identitas distro

- Nama, versi, dan logo: `/usr/lib/os-release`, `/etc/os-release`, `/etc/issue`, `/etc/issue.net`, `/etc/lsb-release`
- Logo pixel art berbingkai lingkaran: `usr/share/backgrounds/penguos/logo.svg`
- Wallpaper default PenguOS
- Boot splash (Plymouth) dengan logo dan animasi spinner: `/usr/share/plymouth/themes/penguos`
- Fastfetch dengan logo ASCII: `/etc/pengu/logo.txt`
- Menu GRUB pada sistem terinstal: `/etc/default/grub.d/penguos.cfg`

### Konfigurasi sistem

- Locale Indonesia dan zona waktu `Asia/Jakarta`
- Mirror repositori Indonesia untuk apt
- Layanan yang dimatikan saat boot untuk menghemat RAM: `cups-browsed`, `ModemManager`, `avahi-daemon`, `apport`, `whoopsie`
- zram (zstd, 40%) dan `vm.swappiness=10`
- Skrip otomatis pasca-instalasi `pengu-firstrun`

### Skrip first-run

`/usr/local/bin/pengu-firstrun` dijalankan sekali per pengguna lewat `/etc/xdg/autostart/pengu-firstrun.desktop`. Skrip ini:

- menyalin templat proyek ke `~/GameDev`
- mengatur tema, ikon, font, dan wallpaper
- membuat pintasan keyboard
- menempatkan ikon Godot, VS Code, Krita, dan Pixelorama di desktop
- mengatur Git dan memasang ekstensi Godot untuk VS Code

Pintasan keyboard yang diatur skrip:

| Pintasan | Aplikasi |
|---|---|
| `Super+G` | Godot Engine |
| `Super+C` | Visual Studio Code |
| `Super+K` | Krita |
| `Super+P` | Pixelorama |
| `Super+T` | Tiled |
| `Super+Enter` | Terminal |

### Struktur proyek otomatis

```
~/GameDev/
├── Assets/
│   ├── Sprites/
│   ├── Tilesets/
│   ├── Audio/{Music,SFX}/
│   ├── Fonts/
│   └── UI/
├── Scenes/
├── Scripts/
├── Prefabs/
├── Exports/
├── Docs/
├── .gitignore
└── README.md
```

## Struktur repositori

Folder `files/` mencerminkan jalur berkas di sistem PenguOS. Isinya hanya skrip dan konfigurasi buatan sendiri, bukan ISO.

```
files/
├── etc/
│   ├── pengu/              # templat proyek, logo, logo ASCII
│   ├── skel/.config/       # default pengguna baru (Fastfetch, dll.)
│   ├── xdg/autostart/      # autostart skrip first-run
│   ├── issue, issue.net
├── usr/
│   ├── lib/os-release
│   ├── local/bin/pengu-firstrun
│   ├── share/applications/ # peluncur Godot dan Pixelorama
│   ├── share/backgrounds/penguos/
│   └── share/plymouth/themes/penguos/
```

## Cara membangun ISO

1. Pasang Cubic di Ubuntu host dan siapkan ISO **xubuntu-24.04.5-desktop-amd64.iso**.
2. Buat proyek Cubic baru dari ISO tersebut.
3. Di terminal chroot Cubic, tambahkan repositori VS Code dan PPA Fastfetch, lalu pasang paket yang dibutuhkan.
4. Unduh Godot dan Pixelorama dari halaman rilis resminya ke `/opt`.
5. Salin isi `files/` ke chroot sesuai jalurnya, lalu atur izin skrip: `chmod +x /usr/local/bin/pengu-firstrun`.
6. Daftarkan tema Plymouth dengan `update-alternatives`.
7. Tulis berkas identitas distro **paling akhir**.
8. Jalankan Generate di Cubic.

Hal yang sebaiknya dihindari saat remaster:

- Jangan menghapus paket snap dengan `apt purge` (Thunderbird, Firefox, snapd, dan sejenisnya).
- Jangan menjalankan `apt upgrade` penuh. Cukup `apt update` lalu `apt install`.
- Jangan menjalankan `apt autoremove` sebelum memeriksanya dengan `--dry-run`.
- Jangan menimpa `os-release` dengan `dpkg-divert --rename`. Gunakan `--no-rename`.

## Instalasi dan verifikasi

1. Verifikasi ISO: `sha256sum -c penguos-1.0-amd64.sha256`
2. Boot ISO di VM atau perangkat nyata, lalu pilih **Try or Install**.
3. Tunggu 2 sampai 3 menit di sesi live sebelum membuka installer, supaya snap installer selesai dimuat.
4. Klik **Install PenguOS 1.0** dan ikuti langkahnya.

## Keterbatasan dan masalah yang diketahui

- **Boot splash di sesi live.** Initrd sesi live berasal dari ISO Xubuntu asli (struktur ISO berlapis), sehingga splash PenguOS belum tampil di sesi live. Tema didaftarkan di sistem agar dipakai pada sistem yang diinstal ke disk.
- **Teks "Xubuntu" di installer.** Installer snap `ubuntu-desktop-bootstrap` mengambil nama dari opsi flavor yang daftarnya tetap, sehingga halaman pembuka masih menampilkan nama Xubuntu.
- **Paket snap.** Menghapus paket snap dengan `apt purge` membuat daftar seed snapd tidak sinkron dan menggagalkan instalasi installer. Karena itu paket snap tidak dihapus.

## Kredit dan lisensi

- Dibuat oleh **PenguinLV999**.
- Skrip dan konfigurasi pada repositori ini dilisensikan di bawah lisensi yang tercantum pada berkas `LICENSE`.
- Ikon Godot Engine berasal dari [godotengine.org/press](https://godotengine.org/press/) dengan lisensi CC BY 4.0.
- Godot Engine, Pixelorama, Krita, Inkscape, dan aplikasi lain mengikuti lisensi masing-masing.
- PenguOS berbasis Xubuntu, tetapi **tidak berafiliasi dengan atau didukung oleh Canonical maupun proyek Xubuntu**. Ubuntu dan Xubuntu adalah merek dagang pemiliknya masing-masing.
- Daftar kredit lengkap ada di `CREDITS.md`.
