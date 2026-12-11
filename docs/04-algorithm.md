# 04 · Algorithm Design: Flowchart dan Pseudocode per Fitur Wajib

**Minggu:** PTS−1 · **Dinilai di:** PTS, kriteria *Algorithm (flowchart + pseudocode)* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Algorithm Design.** Setiap Fitur Wajib ditulis sebagai langkah yang cukup kaku untuk diterjemahkan ke kode, dan cukup jelas untuk dibaca pemilik UMKM. Bagian kasus tepi melatih **Evaluation**: kamu mencari di mana algoritmamu bisa salah sebelum kodenya ada.

## 1. Yang harus ada

Untuk **setiap** Fitur Wajib (FW1, FW2, dan seterusnya, sama dengan README bagian 5), ada empat bagian:

- [ ] **Input dan output**: data apa yang masuk (nama atribut dari `03`) dan apa yang keluar, termasuk pesan galat.
- [ ] **1 flowchart Mermaid** dengan node `Mulai` dan `Selesai`, dan **minimal 1 keputusan** (belah ketupat) yang punya **tepat 2 cabang berlabel** (misalnya `Ya` dan `Tidak`).
- [ ] **Pseudocode** yang memakai **nama atribut yang sama persis** dengan model data di `03`.
- [ ] **Minimal 1 kasus tepi**, dengan hasil yang diharapkan.

Ditambah satu bagian untuk seluruh file:

- [ ] **1 uji tangan** untuk FW yang paling rumit: satu contoh input yang kamu jalankan sendiri baris demi baris sampai keluar output.

## 2. Cara mengerjakan

### 2.1 Aturan pseudocode

- Kata kunci: `JIKA ... MAKA ... SELAIN ITU`, `UNTUK SETIAP ... DALAM ...`, `SELAMA`, `KEMBALIKAN`. Nama proses ditulis `NAMA_PROSES(input)`.
- Satu langkah satu baris. Isi blok ditulis menjorok.
- Tidak ada kata yang tidak bisa diprogram: "secukupnya", "segera", "biasanya", "kalau perlu".
- Angka aturan ditulis jelas, dan asalnya ada di `03` (misalnya `estimasiHari` dari pola P2).

### 2.2 Aturan flowchart

- Oval untuk mulai dan selesai: `S(["Mulai"])`. Kotak untuk langkah: `A["Hitung total"]`. Belah ketupat untuk keputusan: `D{"Stok kurang dari 5?"}`.
- Setiap keputusan punya tepat 2 cabang berlabel: `D -- "Ya" --> ...` dan `D -- "Tidak" --> ...`. Cabang tanpa label adalah tempat bug bersembunyi.
- Perulangan digambar sebagai panah yang kembali ke keputusan sebelumnya.
- Label selalu diberi tanda kutip, dan jangan memakai `end` sebagai ID node.

### 2.3 Mencari kasus tepi

Bug paling sering muncul di batas, bukan di tengah. Tanyakan untuk setiap input:

- Bagaimana kalau kosong, nol, atau negatif?
- Bagaimana kalau tepat di batas aturan, dan satu langkah di luar batas?
- Bagaimana kalau datanya sangat banyak atau sangat besar?
- Bagaimana kalau ada dua pilihan sekaligus, atau data yang sama dimasukkan dua kali?
- Bagaimana kalau hasilnya jatuh di hari libur atau jam tutup?

Kasus tepi di sini menjadi bahan kasus uji di `05-testing.md`.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini hanya menunjukkan **satu** fitur (FW2), dan FW2 juga dipilih untuk uji tangan karena paling rumit. File milikmu memuat empat bagian untuk **setiap** FW, ditambah satu uji tangan.

### FW2 · Janji ambil otomatis

**Input:** `tglMasuk` (tanggal), `kodePekerjaan` (daftar kode), tabel `JENIS_PEKERJAAN` (`kode`, `estimasiHari`).
**Output:** `janjiAmbil` (tanggal), atau pesan galat. Kios tutup hari Minggu, jadi lama pengerjaan dihitung dalam hari kerja.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca tglMasuk dan kodePekerjaan"]
    I --> D1{"kodePekerjaan kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Pilih minimal satu pekerjaan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["lama ← 0"]
    L0 --> D2{"Masih ada kode yang belum dicek?"}
    D2 -- "Ya" --> D3{"Kode ada di JENIS_PEKERJAAN?"}
    D3 -- "Tidak" --> E2["Tampilkan galat: Pekerjaan tidak dikenal"]
    E2 --> X
    D3 -- "Ya" --> M["lama ← MAKS(lama, estimasiHari)"]
    M --> D2
    D2 -- "Tidak" --> J0["janjiAmbil ← tglMasuk; sisa ← lama"]
    J0 --> D4{"sisa > 0?"}
    D4 -- "Ya" --> J1["janjiAmbil ← janjiAmbil + 1 hari"]
    J1 --> D5{"janjiAmbil hari Minggu?"}
    D5 -- "Ya" --> D4
    D5 -- "Tidak" --> J2["sisa ← sisa - 1"]
    J2 --> D4
    D4 -- "Tidak" --> O["Tampilkan janjiAmbil"]
    O --> X
```

**Pseudocode**

```text
HITUNG_JANJI_AMBIL(tglMasuk, kodePekerjaan, JENIS_PEKERJAAN)
  JIKA kodePekerjaan kosong MAKA
    KEMBALIKAN galat "Pilih minimal satu pekerjaan"
  lama ← 0
  UNTUK SETIAP kode DALAM kodePekerjaan
    JIKA kode tidak ada di JENIS_PEKERJAAN MAKA
      KEMBALIKAN galat "Pekerjaan tidak dikenal: " + kode
    lama ← MAKS(lama, JENIS_PEKERJAAN[kode].estimasiHari)
  janjiAmbil ← tglMasuk
  sisa ← lama
  SELAMA sisa > 0
    janjiAmbil ← janjiAmbil + 1 hari
    JIKA janjiAmbil bukan hari Minggu MAKA
      sisa ← sisa - 1
  KEMBALIKAN janjiAmbil
```

`MAKS`, bukan jumlah: jam T11 (mesin dan kaca) selesai dalam 4 hari kerja, sama dengan lama mesin saja. Cek ke data `01`: dengan aturan ini, 20 dari 20 tiket contoh selesai paling lambat pada janji ambilnya.

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kodePekerjaan` kosong | Galat "Pilih minimal satu pekerjaan"; tiket tidak disimpan | FW1: setiap tiket memuat pekerjaan |
| K2 | Masuk Sabtu, pekerjaan `KCA` (1 hari) | `janjiAmbil` = Senin, Minggu dilewati | Kios tutup Minggu (`01`) |
| K3 | Pekerjaan `MSN` dan `KCA` sekaligus | `lama` = 4, bukan 5 | Pola P2 dan tiket T11 |

**Uji tangan (FW2, fitur paling rumit):** masuk Rabu, `kodePekerjaan` = `["MSN", "KCA"]`

| Langkah | `lama` | `janjiAmbil` | `sisa` |
|---|---|---|---|
| Kode `MSN`: MAKS(0, 4) | 4 | | |
| Kode `KCA`: MAKS(4, 1) | 4 | | |
| Mulai hitung hari | 4 | Rabu | 4 |
| +1 hari | 4 | Kamis | 3 |
| +1 hari | 4 | Jumat | 2 |
| +1 hari | 4 | Sabtu | 1 |
| +1 hari, Minggu dilewati | 4 | Minggu | 1 |
| +1 hari | 4 | Senin | 0 |

Output: `janjiAmbil` = **Senin**.

## 4. Cek sebelum commit

- [ ] Setiap FW di README punya bagian di file ini.
- [ ] Setiap flowchart punya Mulai, Selesai, dan keputusan dengan dua cabang berlabel, serta tampil sebagai gambar di github.com.
- [ ] Nama atribut di pseudocode sama persis dengan model data di `03`.
- [ ] Setiap FW punya minimal 1 kasus tepi, dan ada 1 uji tangan untuk FW paling rumit yang sudah kujalankan sendiri.
- [ ] Langkah dan keputusan di flowchart sama dengan pseudocode-nya (cek diri, supaya kode nanti tidak bingung mengikuti yang mana).

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

Salin blok FW di bawah ini sekali untuk setiap FW. Nomori kasus tepi berurutan di seluruh file (K1, K2, dan seterusnya). Uji tangan ditulis sekali saja, di bagian paling bawah.

### FW1 · Data akuarium dan kapasitasnya

**Input:** `idAkuarium` (teks), `namaAkuarium` (teks), `kapasitasMaks` (angka), `jumlahHidup` (angka, default `0`), `catatanJenis` (teks), daftar `AKUARIUM`.
**Output:** Data `AKUARIUM` tersimpan (baru atau diperbarui) dan pesan berhasil, atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idAkuarium, namaAkuarium, kapasitasMaks, jumlahHidup, catatanJenis"]
    I --> D1{"namaAkuarium kosong?"}
    D1 -- "Ya" --> E1["Tampilkan galat: Nama akuarium wajib diisi"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> D2{"kapasitasMaks <= 0 atau jumlahHidup < 0?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Kapasitas harus > 0 dan stok >= 0"]
    E2 --> X
    D2 -- "Tidak" --> D3{"idAkuarium sudah ada di AKUARIUM?"}
    D3 -- "Ya" --> U1["Perbarui namaAkuarium, kapasitasMaks, catatanJenis pada AKUARIUM"]
    U1 --> O["Tampilkan data AKUARIUM tersimpan"]
    D3 -- "Tidak" --> C1["Buat idAkuarium unik dan simpan baris baru ke AKUARIUM"]
    C1 --> O
    O --> X
```

**Pseudocode**

```text
SIMPAN_AKUARIUM(idAkuarium, namaAkuarium, kapasitasMaks, jumlahHidup, catatanJenis, AKUARIUM)
  JIKA namaAkuarium kosong MAKA
    KEMBALIKAN galat "Nama akuarium wajib diisi"
  JIKA kapasitasMaks <= 0 ATAU jumlahHidup < 0 MAKA
    KEMBALIKAN galat "Kapasitas harus lebih dari 0 dan jumlahHidup tidak boleh negatif"
  JIKA idAkuarium sudah ada di AKUARIUM MAKA
    AKUARIUM[idAkuarium].namaAkuarium ← namaAkuarium
    AKUARIUM[idAkuarium].kapasitasMaks ← kapasitasMaks
    AKUARIUM[idAkuarium].catatanJenis ← catatanJenis
    KEMBALIKAN AKUARIUM[idAkuarium]
  SELAIN ITU
    idBaru ← BUAT_ID_UNIK("AQ", AKUARIUM)
    barisBaru ← { idAkuarium: idBaru, namaAkuarium, kapasitasMaks, jumlahHidup, catatanJenis }
    TAMBAHKAN barisBaru ke AKUARIUM
    KEMBALIKAN barisBaru
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K1 | `kapasitasMaks` = `0` atau `-5` | Galat `"Kapasitas harus lebih dari 0 dan jumlahHidup tidak boleh negatif"`; data tidak disimpan | FW1: kapasitas harus bernilai positif (`03` P2) |
| K2 | `namaAkuarium` kosong (`""`) | Galat `"Nama akuarium wajib diisi"`; data tidak disimpan | FW1: setiap akuarium harus dapat dikenali |

### FW2 · Catat ikan masuk/terjual/mati per akuarium

**Input:** `idAkuarium` (teks), `tanggal` (tanggal), `jenisIkan` (teks), `tipeMutasi` (teks: `"masuk"`, `"terjual"`, `"mati"`), `jumlah` (angka), `keterangan` (teks), daftar `AKUARIUM`, daftar `MUTASI_IKAN`.
**Output:** Baris baru tersimpan di `MUTASI_IKAN` dan `jumlahHidup` pada `AKUARIUM` terkait diperbarui, atau pesan galat.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca idAkuarium, tanggal, jenisIkan, tipeMutasi, jumlah, keterangan"]
    I --> D1{"idAkuarium ada di AKUARIUM?"}
    D1 -- "Tidak" --> E1["Tampilkan galat: Akuarium tidak ditemukan"]
    E1 --> X(["Selesai"])
    D1 -- "Ya" --> D2{"jenisIkan kosong atau jumlah <= 0?"}
    D2 -- "Ya" --> E2["Tampilkan galat: Jenis ikan wajib diisi dan jumlah > 0"]
    E2 --> X
    D2 -- "Tidak" --> D3{"tipeMutasi salah satu dari masuk, terjual, mati?"}
    D3 -- "Tidak" --> E3["Tampilkan galat: Tipe mutasi tidak valid"]
    E3 --> X
    D3 -- "Ya" --> D4{"tipeMutasi == masuk?"}
    D4 -- "Ya" --> A1["akuarium.jumlahHidup <- akuarium.jumlahHidup + jumlah"]
    A1 --> S1["Buat idMutasi unik dan simpan baris ke MUTASI_IKAN"]
    D4 -- "Tidak" --> D5{"jumlah > akuarium.jumlahHidup?"}
    D5 -- "Ya" --> E4["Tampilkan galat: Jumlah keluar/mati melebihi stok hidup"]
    E4 --> X
    D5 -- "Tidak" --> A2["akuarium.jumlahHidup <- akuarium.jumlahHidup - jumlah"]
    A2 --> S1
    S1 --> O["Tampilkan mutasi tersimpan dan jumlahHidup terbaru"]
    O --> X
```

**Pseudocode**

```text
CATAT_MUTASI_IKAN(idAkuarium, tanggal, jenisIkan, tipeMutasi, jumlah, keterangan, AKUARIUM, MUTASI_IKAN)
  JIKA idAkuarium tidak ada di AKUARIUM MAKA
    KEMBALIKAN galat "Akuarium tidak ditemukan"
  JIKA jenisIkan kosong ATAU jumlah <= 0 MAKA
    KEMBALIKAN galat "Jenis ikan wajib diisi dan jumlah harus lebih dari 0"
  JIKA tipeMutasi bukan "masuk" DAN tipeMutasi bukan "terjual" DAN tipeMutasi bukan "mati" MAKA
    KEMBALIKAN galat "Tipe mutasi tidak valid"
  akuarium ← AKUARIUM[idAkuarium]
  JIKA tipeMutasi == "masuk" MAKA
    akuarium.jumlahHidup ← akuarium.jumlahHidup + jumlah
  SELAIN ITU
    JIKA jumlah > akuarium.jumlahHidup MAKA
      KEMBALIKAN galat "Jumlah keluar/mati melebihi stok hidup di akuarium"
    akuarium.jumlahHidup ← akuarium.jumlahHidup - jumlah
  idBaru ← BUAT_ID_UNIK("M", MUTASI_IKAN)
  mutasiBaru ← { idMutasi: idBaru, idAkuarium, tanggal, jenisIkan, tipeMutasi, jumlah, keterangan }
  TAMBAHKAN mutasiBaru ke MUTASI_IKAN
  KEMBALIKAN mutasiBaru, akuarium.jumlahHidup
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K3 | `tipeMutasi` = `"mati"` dengan `jumlah` = `10` saat `akuarium.jumlahHidup` = `4` | Galat `"Jumlah keluar/mati melebihi stok hidup di akuarium"`; `jumlahHidup` tetap `4`, mutasi tidak disimpan | Kasus 98: mencegah selisih dan stok hidup menjadi negatif (`03` P1) |
| K4 | `jumlah` = `0` atau `-2` | Galat `"Jenis ikan wajib diisi dan jumlah harus lebih dari 0"`; mutasi tidak disimpan | FW2: setiap mutasi bernilai positif |

### FW3 · Peringatan akuarium terlalu padat

**Input:** Daftar `AKUARIUM` (`idAkuarium`, `namaAkuarium`, `kapasitasMaks`, `jumlahHidup`).
**Output:** Daftar `daftarStatus` berisi status kepadatan tiap akuarium (`statusPadat`: `"Terlalu Padat"` / `"Penuh"` / `"Aman"`, `kelebihan`) dan `daftarPeringatan` berisi akuarium yang melebihi kapasitas, atau pesan jika daftar `AKUARIUM` kosong.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca daftar AKUARIUM"]
    I --> D1{"Daftar AKUARIUM kosong?"}
    D1 -- "Ya" --> E1["Tampilkan pesan: Belum ada data akuarium"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["daftarStatus <- []; daftarPeringatan <- []"]
    L0 --> D2{"Masih ada akuarium yang belum dicek?"}
    D2 -- "Ya" --> D3{"jumlahHidup > kapasitasMaks?"}
    D3 -- "Ya" --> A1["kelebihan <- jumlahHidup - kapasitasMaks; statusPadat <- Terlalu Padat; tambah ke daftarStatus dan daftarPeringatan"]
    A1 --> D2
    D3 -- "Tidak" --> D4{"jumlahHidup == kapasitasMaks?"}
    D4 -- "Ya" --> A2["kelebihan <- 0; statusPadat <- Penuh; tambah ke daftarStatus"]
    A2 --> D2
    D4 -- "Tidak" --> A3["kelebihan <- 0; statusPadat <- Aman; tambah ke daftarStatus"]
    A3 --> D2
    D2 -- "Tidak" --> O["Tampilkan daftarStatus dan daftarPeringatan"]
    O --> X
```

**Pseudocode**

```text
CEK_KEPADATAN_AKUARIUM(AKUARIUM)
  JIKA AKUARIUM kosong MAKA
    KEMBALIKAN { daftarStatus: [], daftarPeringatan: [], pesan: "Belum ada data akuarium" }
  daftarStatus ← []
  daftarPeringatan ← []
  UNTUK SETIAP aq DALAM AKUARIUM
    JIKA aq.jumlahHidup > aq.kapasitasMaks MAKA
      kelebihan ← aq.jumlahHidup - aq.kapasitasMaks
      statusPadat ← "Terlalu Padat"
    SELAIN ITU
      kelebihan ← 0
      JIKA aq.jumlahHidup == aq.kapasitasMaks MAKA
        statusPadat ← "Penuh"
      SELAIN ITU
        statusPadat ← "Aman"
    item ← { idAkuarium: aq.idAkuarium, namaAkuarium: aq.namaAkuarium, kelebihan, statusPadat }
    TAMBAHKAN item ke daftarStatus
    JIKA statusPadat == "Terlalu Padat" MAKA
      TAMBAHKAN item ke daftarPeringatan
  KEMBALIKAN { daftarStatus, daftarPeringatan }
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K5 | Tepat di batas (`jumlahHidup` = `30`, `kapasitasMaks` = `30`) dan satu langkah di luar batas (`jumlahHidup` = `31`, `kapasitasMaks` = `30`) | Saat `30`: `statusPadat` = `"Penuh"`, belum masuk `daftarPeringatan`. Saat `31`: `statusPadat` = `"Terlalu Padat"`, `kelebihan` = `1`, masuk `daftarPeringatan` | FW3 dan `03` P2 (`jumlahHidup > kapasitasMaks`) |
| K6 | Daftar `AKUARIUM` kosong (`[]`) | Mengembalikan daftar kosong dan pesan `"Belum ada data akuarium"` tanpa error | FW1/FW3: kondisi awal aplikasi kosong |

### FW4 · Tingkat kematian per jenis ikan

**Input:** Daftar `MUTASI_IKAN` (`jenisIkan`, `tipeMutasi`, `jumlah`).
**Output:** Daftar ringkasan per `jenisIkan` berisi `jenisIkan`, `totalMasuk`, `totalMati`, `tingkatKematian` (persen) dan `catatan`, atau pesan jika `MUTASI_IKAN` kosong.

**Flowchart**

```mermaid
flowchart TD
    S(["Mulai"]) --> I["Baca daftar MUTASI_IKAN"]
    I --> D1{"Daftar MUTASI_IKAN kosong?"}
    D1 -- "Ya" --> E1["Tampilkan pesan: Belum ada catatan mutasi ikan"]
    E1 --> X(["Selesai"])
    D1 -- "Tidak" --> L0["rekap <- {}; hasil <- []"]
    L0 --> D2{"Masih ada mutasi yang belum dihitung?"}
    D2 -- "Ya" --> D3{"tipeMutasi == masuk?"}
    D3 -- "Ya" --> A1["Tambahkan jumlah ke rekap[jenisIkan].totalMasuk"]
    A1 --> D2
    D3 -- "Tidak" --> D4{"tipeMutasi == mati?"}
    D4 -- "Ya" --> A2["Tambahkan jumlah ke rekap[jenisIkan].totalMati"]
    A2 --> D2
    D4 -- "Tidak" --> D2
    D2 -- "Tidak" --> D5{"Masih ada jenisIkan di rekap?"}
    D5 -- "Ya" --> D6{"totalMasuk > 0?"}
    D6 -- "Ya" --> A3["tingkatKematian <- (totalMati / totalMasuk) * 100"]
    A3 --> A5["Tambahkan ringkasan jenisIkan ke hasil"]
    A5 --> D5
    D6 -- "Tidak" --> A4["tingkatKematian <- 0; catatan <- Belum ada data masuk"]
    A4 --> A5
    D5 -- "Tidak" --> O["Tampilkan hasil tingkat kematian per jenis ikan"]
    O --> X
```

**Pseudocode**

```text
HITUNG_TINGKAT_KEMATIAN(MUTASI_IKAN)
  JIKA MUTASI_IKAN kosong MAKA
    KEMBALIKAN [], "Belum ada catatan mutasi ikan"
  rekap ← {}
  UNTUK SETIAP m DALAM MUTASI_IKAN
    JIKA m.jenisIkan tidak ada di rekap MAKA
      rekap[m.jenisIkan] ← { totalMasuk: 0, totalMati: 0 }
    JIKA m.tipeMutasi == "masuk" MAKA
      rekap[m.jenisIkan].totalMasuk ← rekap[m.jenisIkan].totalMasuk + m.jumlah
    SELAIN ITU JIKA m.tipeMutasi == "mati" MAKA
      rekap[m.jenisIkan].totalMati ← rekap[m.jenisIkan].totalMati + m.jumlah
  hasil ← []
  UNTUK SETIAP jenis DALAM rekap
    masuk ← rekap[jenis].totalMasuk
    mati ← rekap[jenis].totalMati
    JIKA masuk > 0 MAKA
      persen ← PEMBULATAN((mati / masuk) * 100, 1)
      catatan ← "Valid"
    SELAIN ITU
      persen ← 0
      catatan ← "Belum ada data masuk"
    TAMBAHKAN { jenisIkan: jenis, totalMasuk: masuk, totalMati: mati, tingkatKematian: persen, catatan } ke hasil
  KEMBALIKAN hasil
```

**Kasus tepi**

| ID | Kasus | Hasil yang diharapkan | Sumber aturan |
|---|---|---|---|
| K7 | Suatu `jenisIkan` hanya punya mutasi `"mati"` (`jumlah` = `3`) tanpa mutasi `"masuk"` (`totalMasuk` = `0`) | Tidak terjadi error pembagian nol; `tingkatKematian` = `0`, `catatan` = `"Belum ada data masuk"` | Evaluasi batas pembagian nol pada FW4 |
| K8 | Suatu `jenisIkan` punya mutasi `"masuk"` (`20`) dan `"terjual"` (`8`) tanpa mutasi `"mati"` | `totalMati` = `0`, `tingkatKematian` = `0%`, `catatan` = `"Valid"` | FW4 dan `03` P3 |

### Uji tangan: FW4

Input yang dicoba (`MUTASI_IKAN`):
1. `M-001`: `jenisIkan` = `"Neon Tetra"`, `tipeMutasi` = `"masuk"`, `jumlah` = `40`
2. `M-002`: `jenisIkan` = `"Neon Tetra"`, `tipeMutasi` = `"terjual"`, `jumlah` = `10`
3. `M-003`: `jenisIkan` = `"Neon Tetra"`, `tipeMutasi` = `"mati"`, `jumlah` = `6`
4. `M-004`: `jenisIkan` = `"Goldfish"`, `tipeMutasi` = `"mati"`, `jumlah` = `2` (belum ada mutasi `"masuk"`)

| Langkah | `rekap["Neon Tetra"]` | `rekap["Goldfish"]` | `hasil` |
|---|---|---|---|
| Inisialisasi | tidak ada | tidak ada | `[]` |
| Proses `M-001` (`Neon Tetra`, `masuk`, `40`) | `{ totalMasuk: 40, totalMati: 0 }` | tidak ada | `[]` |
| Proses `M-002` (`Neon Tetra`, `terjual`, `10`) | `{ totalMasuk: 40, totalMati: 0 }` | tidak ada | `[]` |
| Proses `M-003` (`Neon Tetra`, `mati`, `6`) | `{ totalMasuk: 40, totalMati: 6 }` | tidak ada | `[]` |
| Proses `M-004` (`Goldfish`, `mati`, `2`) | `{ totalMasuk: 40, totalMati: 6 }` | `{ totalMasuk: 0, totalMati: 2 }` | `[]` |
| Hitung `Neon Tetra`: `masuk = 40 > 0`, `(6 / 40) * 100 = 15.0` | `{ totalMasuk: 40, totalMati: 6 }` | `{ totalMasuk: 0, totalMati: 2 }` | `[{ jenisIkan: "Neon Tetra", totalMasuk: 40, totalMati: 6, tingkatKematian: 15.0, catatan: "Valid" }]` |
| Hitung `Goldfish`: `masuk = 0`, guard pembagian nol aktif | `{ totalMasuk: 40, totalMati: 6 }` | `{ totalMasuk: 0, totalMati: 2 }` | `[..., { jenisIkan: "Goldfish", totalMasuk: 0, totalMati: 2, tingkatKematian: 0, catatan: "Belum ada data masuk" }]` |

Output: `[{ jenisIkan: "Neon Tetra", totalMasuk: 40, totalMati: 6, tingkatKematian: 15.0, catatan: "Valid" }, { jenisIkan: "Goldfish", totalMasuk: 0, totalMati: 2, tingkatKematian: 0, catatan: "Belum ada data masuk" }]`.
