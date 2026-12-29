# Zorin OS Setup: Dock Auto-Hide, Super+V Clipboard, Screenshot, Thumbnail Video, Volume Merah, dan Debloat

Setup kecil yang saya pakai setelah install ulang **Zorin OS 18.2 Core**.

Hasilnya:

- Dock/taskbar bawah ala macOS yang auto-hide
- Screenshot pakai **Super+Shift+S**
- Clipboard history ala Windows pakai **Super+V**
- Thumbnail video muncul di file manager
- Volume bisa lewat 100% sampai zona merah
- Beberapa aplikasi bawaan yang tidak saya pakai dihapus

> **Peringatan:** command debloat di bawah benar-benar menghapus LibreOffice, Brasero, Rhythmbox, Simple Scan, Totem, dan Evolution. Kalau masih memakai salah satunya, jangan jalankan bagian debloat, atau hapus nama paketnya dari command `apt purge`.

## Command gabungan

Kalau mau menjalankan semuanya sekaligus:

```bash
sudo apt update && sudo apt install -y gnome-shell-extension-zorin-dash gnome-shell-extension-manager ffmpegthumbnailer gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav && gsettings set org.gnome.shell.keybindings show-screenshot-ui "['<Super><Shift>s']" && gsettings set org.gnome.shell.keybindings toggle-message-tray "[]" && gsettings set org.gnome.desktop.sound allow-volume-above-100-percent true && sudo add-apt-repository -y ppa:saikatnjm/superv && sudo apt install -y superv && sudo apt purge -y 'libreoffice*' brasero brasero-cdrkit rhythmbox simple-scan totem evolution evolution-plugin-bogofilter evolution-plugin-pstimport && sudo apt autoremove --purge -y && rm -rf ~/.cache/thumbnails/* && nautilus -q
```

## Command terpisah

Kalau cuma mau mengambil sebagian, jalankan bagian yang dibutuhkan saja.

### 1. Update daftar paket

```bash
sudo apt update
```

Memperbarui daftar paket sebelum install aplikasi.

### 2. Install ZorinDash dan Extension Manager

```bash
sudo apt install -y gnome-shell-extension-zorin-dash gnome-shell-extension-manager
```

- **ZorinDash**: dock/taskbar bawah ala macOS yang auto-hide dan muncul lagi saat kursor menyentuh tepi bawah layar.
- **Extension Manager**: aplikasi untuk menyalakan, mematikan, dan mengatur extension GNOME.

Command di atas baru memasang ZorinDash, belum menyalakannya. Setelah itu:

1. Logout, lalu login lagi.
2. Buka **Extension Manager**.
3. Masuk ke tab **Installed**.
4. Centang/nyalakan **ZorinDash**.
5. Matikan **Zorin Taskbar** bawaan supaya taskbar tidak dobel.

### 3. Screenshot pakai Super+Shift+S

```bash
gsettings set org.gnome.shell.keybindings show-screenshot-ui "['<Super><Shift>s']"
```

Mengatur shortcut screenshot GNOME menjadi **Super+Shift+S**, mirip Snipping Tool di Windows.

### 4. Matikan fungsi bawaan Super+V

```bash
gsettings set org.gnome.shell.keybindings toggle-message-tray "[]"
```

Secara bawaan, **Super+V** di GNOME membuka notifikasi/kalender. Command ini mematikan shortcut tersebut supaya Super+V bisa dipakai clipboard history.

### 5. Install SuperV untuk clipboard history

```bash
sudo add-apt-repository -y ppa:saikatnjm/superv
sudo apt install -y superv
```

**SuperV** adalah clipboard history ala Win+V di Windows. Tekan **Super+V**, pilih teks atau gambar yang pernah dicopy, lalu paste.

SuperV dipasang dari PPA pihak ketiga `ppa:saikatnjm/superv`.

> **Catatan SuperV:** setelah install, buka SuperV sekali dari menu aplikasi, lalu hidupkan/enable kalau ada tombolnya. Logout lalu login lagi bila **Super+V** belum jalan, baru tes Super+V. Kalau langsung bisa tanpa dibuka dulu, aman, lanjut saja.

### 6. Thumbnail video di file manager

```bash
sudo apt install -y ffmpegthumbnailer gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav
rm -rf ~/.cache/thumbnails/*
nautilus -q
```

- `ffmpegthumbnailer` dan plugin GStreamer membuat file manager bisa menampilkan thumbnail video.
- `rm -rf ~/.cache/thumbnails/*` menghapus cache thumbnail lama.
- `nautilus -q` me-restart file manager. Tidak perlu logout.

### 7. Volume lewat 100% sampai zona merah

```bash
gsettings set org.gnome.desktop.sound allow-volume-above-100-percent true
```

Mengaktifkan over-amplification GNOME. Slider volume bisa digeser melewati 100% sampai zona merah, berguna kalau suara laptop terasa terlalu kecil.

### 8. Debloat aplikasi bawaan

```bash
sudo apt purge -y 'libreoffice*' brasero brasero-cdrkit rhythmbox simple-scan totem evolution evolution-plugin-bogofilter evolution-plugin-pstimport
sudo apt autoremove --purge -y
```

Command pertama menghapus aplikasi yang tidak saya pakai. Command kedua membersihkan dependensi yang tertinggal.

Aplikasi yang dihapus:

- **LibreOffice**: Writer, Calc, Impress, Draw, dan aplikasi office lainnya.
- **Brasero**: membakar CD/DVD dan membuat ISO dari disk.
- **Rhythmbox**: pemutar dan library musik lokal.
- **Simple Scan**: scan dokumen dari printer/scanner.
- **Totem**: pemutar video bawaan GNOME. Saya lebih nyaman memakai VLC.
- **Evolution**: aplikasi email, kalender, kontak, dan tugas ala Outlook.

`evolution-data-server` sengaja tidak dihapus karena masih dipakai layanan kalender dan kontak GNOME.

## Setelah command selesai

1. Logout, lalu login lagi.
2. Buka **Extension Manager**.
3. Nyalakan **ZorinDash**.
4. Matikan **Zorin Taskbar** bawaan supaya taskbar tidak dobel.
5. Buka aplikasi **SuperV** sekali untuk menyelesaikan setup awal.
6. Tes **Super+V** untuk clipboard history.
7. Tes **Super+Shift+S** untuk screenshot.
8. Buka folder berisi video untuk mengecek thumbnail.
9. Geser slider volume melewati 100% untuk mengecek zona merah.

## Mengembalikan shortcut bawaan

Kalau mau mengembalikan fungsi bawaan Super+V untuk notifikasi/kalender:

```bash
gsettings reset org.gnome.shell.keybindings toggle-message-tray
```

Kalau mau mengembalikan shortcut screenshot bawaan:

```bash
gsettings reset org.gnome.shell.keybindings show-screenshot-ui
```

## Catatan

- Setup ini dibuat untuk kebutuhan pribadi, bukan setup minimal untuk semua orang.
- ZorinDash dan Extension Manager dipasang dari repository yang tersedia di Zorin.
- SuperV dipasang dari PPA pihak ketiga.
- Silakan tambahkan rekomendasi aplikasi, extension, shortcut, atau bagian debloat lain yang menurut kalian berguna.
