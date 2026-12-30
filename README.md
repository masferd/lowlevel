# Masferd // Low-Level Lab

Materi teknis dan laboratorium interaktif berbasis satu berkas `index.html` untuk mempelajari dasar bahasa mesin, arsitektur komputer, keamanan memori, serta konsep kriptografi dan Bitcoin Script secara lokal di browser.

## Ringkasan Isi

- **7 Jendela Trace Interaktif:** Monitor kode dengan tema gelap-hijau (`scrypt-kdf.c`), putih (`hex-inspector.log`), merah (`crypt-alert.sec`), cyan (`x86-trace.asm`), biner (`bit-stream.bin`), stack (`btc-script.vm`), dan amber (`sha256-miner.c`). Mendukung drag-and-drop, minimize/restore melalui dock `TAB:`, pengatur kecepatan, tombol `Tumpuk`/`Rapikan`, serta mode **Layar Penuh** (`Esc` atau tombol `ESC · Tutup`).
- **7 Modul (24 Materi Bertahap):**
  1. Saklar & Bilangan Mesin
  2. Cara Kerja CPU & RAM
  3. Bahasa Mesin Asli (opcode, konteks byte x86-32 vs x86-64, little-endian, magic bytes)
  4. Assembly Dasar (`MOV`, `ADD`, `SUB`, `XOR`, `CMP`/flags, stack LIFO, pointer)
  5. Compiler, OS & Debugger (toolchain, disassembly, breakpoint `0xCC`, `syscall`)
  6. Keamanan Memori (buffer overflow, integer overflow, audit `strings`)
  7. Kriptografi & Bitcoin (SHA-256, `scrypt`, Bitcoin Script)
- **7 Laboratorium Lokal (100% di Browser):**
  1. **Saklar 8-Bit** — konversi biner, desimal unsigned/signed, hex, ASCII, dan informasi opcode x86.
  2. **CPU x86 Mini** — simulator instruksi bertahap (`STEP`/`RUN`) dengan tampilan register, flag, dan stack.
  3. **SHA-256 Asli** — perhitungan hash murni di browser disertai perbandingan bit yang berubah (efek avalanche).
  4. **Bitcoin Script Stack VM** — simulasi eksekusi stack konseptual untuk opcode dasar.
  5. **Little-Endian vs Big-Endian** — visualisasi urutan byte 32-bit di RAM.
  6. **Hex File Analyzer** — membaca berkas lokal (tanpa unggah ke server) untuk menampilkan hex dump 512 byte pertama, deteksi *magic bytes*, estimasi entropi, dan ekstraksi teks ASCII `strings`.
  7. **Stack Frame Visualizer** — simulasi *buffer overflow* 8 byte dengan saklar **Stack Canary ON/OFF**.
- **Progres & Navigasi:** Penyimpanan progres XP/Level lokal via `localStorage`, submenu dropdown `Modul` dan `Lab`, favicon SVG `0x`, dan tombol kembali ke atas (`↑`).

## Cara Menjalankan

1. Simpan berkas aplikasi sebagai `index.html`.
2. Buka langsung di browser modern (Chrome, Firefox, Edge, atau Safari).
3. Tidak memerlukan server, Node.js, database, maupun koneksi internet setelah berkas disimpan.

## Struktur Berkas

```text
.
├── index.html   # Seluruh antarmuka, materi, logika lab, dan styling (single-file)
└── README.md    # Dokumentasi proyek
```

## Catatan Teknis & Batasan

- Seluruh pemrosesan (termasuk **Hex File Analyzer** dan **SHA-256**) dijalankan sepenuhnya di sisi klien tanpa mengirim data ke server eksternal.
- Simulator **CPU x86 Mini** dan **Bitcoin Script Stack VM** bersifat penyederhanaan konsep, bukan emulator perangkat keras penuh dan tidak menggantikan alat kerja lapangan seperti `gdb`, `objdump`, `Ghidra`, atau node Bitcoin sungguhan.
- Hasil **SHA-256** dan konversi **biner/hex/endianness** memakai perhitungan matematis asli sehingga dapat diverifikasi silang dengan alat baris perintah seperti `sha256sum` atau Python `hashlib`.
- Aplikasi dapat di-hosting secara statis (misalnya GitHub Pages, Netlify, atau folder lokal) tanpa konfigurasi tambahan.

## Peringatan Penggunaan

Proyek ini dibuat untuk keperluan pembelajaran, pemahaman arsitektur komputer, rekayasa perangkat lunak, dan audit keamanan defensif. Jangan menggunakan teknik pemeriksaan biner atau pengujian memori terhadap perangkat, jaringan, akun, maupun berkas milik pihak lain tanpa izin tertulis yang sah. Saat menggunakan **Hex File Analyzer**, jangan mengeksekusi berkas asing yang tidak diketahui sumbernya pada sistem utama.

## Lisensi

Bebas digunakan dan disesuaikan untuk kebutuhan belajar pribadi atau dokumentasi internal dengan tetap menyertakan atribusi pembuat asli.
