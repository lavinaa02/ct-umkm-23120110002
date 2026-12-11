# 02 · Decomposition: Pohon Masalah

**Minggu:** PTS−3 · **Dinilai di:** PTS, kriteria *Decomposition* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Decomposition.** Masalah besar ("jam tertukar dan janji meleset") tidak bisa langsung diprogram. Kamu memecahnya sampai setiap bagian cukup kecil untuk dikerjakan dalam satu langkah, lalu menandai bagian mana yang dikerjakan aplikasi.

## 1. Yang harus ada

Satu pohon masalah dalam Mermaid (`flowchart TD`) yang memenuhi semua aturan ini:

- [ ] **Akar (tingkat 0): tepat 1 node**, berisi masalah utama kasusmu dengan kalimatmu sendiri yang **menyebut siapa yang rugi dan kapan** (sama dengan README bagian 2, baris "kalimatku").
- [ ] **Tingkat 1: minimal 3 node.**
- [ ] **Setiap node tingkat 1 punya minimal 2 anak** di tingkat 2.
- [ ] **Setiap cabang tingkat 1 turun sampai tingkat 3** di minimal satu jalurnya.
- [ ] **Setiap Fitur Wajib muncul di minimal 1 node**, ditandai `(FW1)`, `(FW2)`, dan seterusnya.
- [ ] Tabel bukti: **setiap cabang tingkat 1 menyebut minimal 1 kode bukti** dari `01-data-lapangan.md`.
- [ ] Diagram tampil sebagai gambar di github.com (bukan pesan error atau teks mentah).

Anjuran (tidak dinilai sebagai minimum, tetapi memudahkan dibaca): node diberi nomor bertingkat (`1`, `1.1`, `1.1.1`), dan node tingkat 2 dan 3 diawali kata kerja (catat, hitung, tampilkan, cocokkan).

Tidak semua node harus menjadi fitur aplikasi. Sebagian masalah diselesaikan orang, misalnya "sampaikan janji ke pelanggan".

## 2. Cara mengerjakan

1. **Tulis akar.** Satu kalimat masalah yang teramati, bukan solusi, yang menyebut **siapa yang rugi** dan **kapan**. "Pelanggan pulang dengan jam yang salah saat mengambil jam" adalah masalah. "Belum ada aplikasi" bukan masalah, itu solusi yang menyamar.
2. **Pecah akar menjadi 3 sampai 5 bagian.** Cara yang mudah: ikuti urutan kejadian (sebelum, saat, sesudah) atau ikuti siapa yang terlibat.
3. **Turunkan setiap bagian** dengan bertanya "bagian ini terdiri dari langkah apa saja?" Berhenti kalau node sudah bisa dikerjakan dalam satu langkah atau dijawab ya/tidak.
4. **Tandai Fitur Wajib** pada node yang dikerjakan aplikasi.
5. **Cek bukti.** Setiap cabang tingkat 1 harus bisa ditunjukkan di data lapanganmu. Cabang tanpa bukti biasanya karangan.

Menulis Mermaid:

- Selalu beri tanda kutip pada label: `A["1. Penerimaan jam"]`. Titik, titik dua, dan kurung di luar tanda kutip membuat diagram gagal tampil.
- Jangan memakai kata `end` sebagai ID node.
- Lihat hasilnya di [mermaid.live](https://mermaid.live), atau di VS Code dengan ekstensi **Markdown Preview Mermaid Support**, atau langsung di github.com setelah Sync.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**, tidak ada di bank kasus. **Data fiktif untuk keperluan pembelajaran.** Seandainya kasus ini ada di bank kasus, kolom Fitur Wajib-nya berbunyi "Tiket servis bernomor, janji ambil otomatis, daftar jam menginap". Tiga butir itu menjadi **FW1** tiket servis bernomor, **FW2** janji ambil otomatis, **FW3** daftar jam menginap.

### Contoh buruk

```mermaid
flowchart TD
    R["Servis jam kurang efisien"] --> A["Aplikasi"]
    R --> B["Database"]
    R --> C["Kurang teknologi"]
```

Masalahnya: akar tidak teramati ("kurang efisien" bisa berarti apa saja), node tingkat 1 berisi solusi dan teknologi, bukan masalah, dan pohonnya berhenti di tingkat 1.

### Contoh baik

```mermaid
flowchart TD
    R["Pelanggan yang menitipkan jam menerima jam yang salah, atau jamnya belum jadi, saat datang di hari janji ambil"]
    R --> A["1. Penerimaan jam"]
    R --> B["2. Janji ambil"]
    R --> C["3. Pengambilan jam"]
    A --> A1["1.1 Kenali pemilik setiap jam"]
    A --> A2["1.2 Catat pekerjaan yang diminta"]
    A1 --> A11["1.1.1 Beri nomor tiket unik untuk jam yang menginap (FW1)"]
    B --> B1["2.1 Tentukan lama pengerjaan tiap jenis pekerjaan"]
    B --> B2["2.2 Sampaikan janji ke pelanggan"]
    B1 --> B11["2.1.1 Hitung janji ambil dalam hari kerja (FW2)"]
    C --> C1["3.1 Ketahui jam mana yang sudah siap"]
    C --> C2["3.2 Cocokkan nomor tiket saat jam diambil"]
    C1 --> C11["3.1.1 Tampilkan jam menginap urut janji ambil (FW3)"]
    classDef fw fill:#e6f4ea,stroke:#1e7d32,color:#000
    class A11,B11,C11 fw
```

Cek aturan: 1 akar yang menyebut siapa yang rugi (pelanggan yang menitipkan jam) dan kapan (saat datang di hari janji ambil); 3 node tingkat 1; masing-masing punya 2 anak; ketiga cabang turun sampai tingkat 3; FW1, FW2, dan FW3 masing-masing muncul di satu node.

| Cabang tingkat 1 | Bukti dari `01` |
|---|---|
| 1. Penerimaan jam | T06 tertukar dengan T02; T15 hampir tertukar dengan T16 |
| 2. Janji ambil | 5 janji meleset: T02, T06, T11, T15, T19 |
| 3. Pengambilan jam | T02 (pelanggan datang, belum jadi); T11 (pelanggan tanya lewat WA 2 kali) |

## 4. Cek sebelum commit

- [ ] Akar berisi masalah yang teramati (siapa yang rugi dan kapan), bukan solusi atau nama teknologi.
- [ ] Ada minimal 3 node tingkat 1, masing-masing dengan minimal 2 anak dan satu jalur sampai tingkat 3.
- [ ] Setiap Fitur Wajib muncul di satu node dengan tanda `(FW...)`.
- [ ] Setiap cabang tingkat 1 punya bukti dari `01-data-lapangan.md`.
- [ ] Diagram tampil sebagai gambar di github.com.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### 5.1 Fitur Wajib kasusku

| Kode | Fitur Wajib (sama dengan README bagian 5) |
|---|---|
| FW1 | `Data akuarium dan kapasitasnya` |
| FW2 | `catat ikan masuk/terjual/mati per akuarium` |
| FW3 | `peringatan akuarium terlalu padat` |
| FW4 | `tingkat kematian per jenis ikan` |

### 5.2 Pohon masalah

```mermaid
flowchart TD
    R["Pemilik toko ikan hias merugi karena selisih stok dan kematian ikan saat tidak dilakukan pencatatan ikan mati serta kepadatan akuarium melebihi batas ketika ikan baru datang atau saat penjualan berlangsung"]
    R --> A["1. Pengelolaan kapasitas dan kedatangan ikan"]
    R --> B["2. Pencatatan pergerakan stok per akuarium"]
    R --> C["3. Pemantauan kematian dan evaluasi jenis ikan"]
    A --> A1["1.1 Tetapkan batas daya tampung setiap akuarium"]
    A --> A2["1.2 Awasi kepadatan akuarium saat stok baru masuk"]
    A1 --> A11["1.1.1 Simpan data akuarium dan kapasitas maksimalnya (FW1)"]
    A2 --> A21["1.2.1 Tampilkan peringatan jika isi akuarium melebihi kapasitas (FW3)"]
    A2 --> A22["1.2.2 Pindahkan sebagian ikan ke akuarium lain yang masih muat"]
    B --> B1["2.1 Rekam setiap mutasi ikan di masing-masing akuarium"]
    B --> B2["2.2 Bandingkan catatan stok dengan ikan hidup di akuarium"]
    B1 --> B11["2.1.1 Catat jumlah ikan masuk, terjual, dan mati per akuarium (FW2)"]
    B2 --> B21["2.2.1 Cek ulang sisa stok setiap hari Senin dan Kamis"]
    C --> C1["3.1 Tangani ikan mati saat pembersihan pagi dan pengiriman"]
    C --> C2["3.2 Evaluasi jenis ikan yang paling rentan mati"]
    C1 --> C11["3.1.1 Ambil ikan mati dan dokumentasikan jenisnya sebelum dibuang"]
    C2 --> C21["3.2.1 Hitung tingkat kematian per jenis ikan dari total stok masuk (FW4)"]
    classDef fw fill:#e6f4ea,stroke:#1e7d32,color:#000
    class A11,B11,A21,C21 fw
```

### 5.3 Bukti setiap cabang tingkat 1

| Cabang tingkat 1 | Bukti dari `01` |
|---|---|
| 1. Pengelolaan kapasitas dan kedatangan ikan | `N1` (Q4, Q5): kepenuhan terjadi tiap pengiriman hari Senin dan Kamis (aquascape) dan ikan segera dipindahkan karena berisiko mati; `N2` (Q4): ikan jenis goldfish rentan kekurangan oksigen saat padat sehingga dipindahkan ke akuarium yang masih muat. |
| 2. Pencatatan pergerakan stok per akuarium | `N1` (Q1, Q2, Q3): stok dicatat di handphone saat belanja dan dicek ulang Senin & Kamis, namun sering selisih 1–5 ekor karena ikan mati dihitung dari selisih stok awal dengan sisa di akuarium; `N2` (Q3): ikan keluar dicatat saat terjual; `N3` (Q1, Q5): pengiriman disortir dan dicatat di nota belanja. |
| 3. Pemantauan kematian dan evaluasi jenis ikan | `N2` (Q1, Q2, Q5): ikan mati diambil pagi hari, difoto, dan dicatat jenisnya, serta pernah mati satu akuarium karena pompa tercabut; `N3` (Q2, Q4): 100 ekor nila merah mati di perjalanan dalam sebulan terakhir, dan neon tetra paling sering dilaporkan mati setelah baru masuk akuarium karena perubahan pH dan suhu. |
