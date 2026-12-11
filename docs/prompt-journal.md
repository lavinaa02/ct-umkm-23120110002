# AI Prompt Journal

**Minggu:** sepanjang proyek, dari kickoff sampai PAS · **Dinilai di:** PTS, kriteria *AI Prompt Journal* (30 poin) dan PAS, kriteria *AI Prompt Journal lanjutan* (15 poin)

> [!TIP]
> **Pilar CT yang dilatih: Evaluation**, ditambah pilar apa pun yang sedang kamu kerjakan saat bertanya ke AI. AI boleh dipakai sebebasnya. Nilaimu datang dari **menemukan dan membuktikan** kesalahannya, bukan dari seberapa sering kamu bertanya.

## 1. Yang harus ada

**Sampai PTS (rilis `v-pts`)**

- [ ] **Minimal 5 entri**, termasuk **minimal 3 kesalahan AI** yang ditemukan dan dikoreksi dengan bukti (aturannya di bawah).

**Sampai PAS (rilis `v-pas`)**

- [ ] **Minimal 3 entri baru** setelah rilis `v-pts`, termasuk **minimal 1 kesalahan AI baru** yang ditemukan dan dikoreksi dengan bukti.

**Setiap entri** memuat tujuh bagian ini, dengan urutan ini: **Tanggal · Tujuan · Prompt · Ringkasan jawaban AI · Penilaian saya · Koreksi & alasan · Pilar CT.**

**Satu entri dihitung sebagai "kesalahan AI dikoreksi"** kalau memenuhi ketiganya:

1. Penilaian saya: `salah` atau `kurang`.
2. Koreksi & alasan menulis **jawaban yang benar** dan **bukti pemeriksaan** yang bisa diulang orang lain: output kode yang kamu jalankan, kode baris data dari `01` (misalnya T05), uji tangan, atau jawaban narasumber.
3. Koreksi itu **dipakai**: sebut file atau commit tempat hasil koreksinya ada.

Penilaian `salah` atau `kurang` tanpa bukti tidak dihitung sebagai kesalahan AI. Dosen boleh menanyakan entri mana pun saat tanya jawab PAS, jadi tulis hanya yang benar-benar kamu alami dan pahami.

Anjuran (tidak dinilai sebagai minimum): sebarkan entri PTS ke minimal 3 pilar CT berbeda, supaya AI dipakai di setiap tahap blueprint, bukan hanya untuk kode.

## 2. Cara mengerjakan

1. **Tulis entri saat itu juga**, bukan di akhir minggu. Prompt dan jawabannya cepat terlupa.
2. **Salin prompt persis** seperti yang kamu kirim. Sebut nama tool AI-nya di awal. Prompt yang sangat panjang boleh dipotong dengan `[...]`, asal bagian pentingnya tetap ada.
3. **Ringkas jawaban AI** dengan kalimatmu sendiri, maksimal 5 kalimat. Kode boleh ditempel kalau pendek.
4. **Periksa sebelum menilai.** Jalankan kodenya, hitung ulang dari datamu, atau telusuri pseudocode-nya dengan satu contoh. Jangan menilai `benar` hanya karena jawabannya terdengar meyakinkan.
5. **Pilih satu pilar CT** yang paling dilatih di entri itu: Decomposition, Pattern Recognition, Abstraction, Algorithm Design, atau Evaluation.
6. Isi tabel rekap di bagian 5 setiap kali menambah entri.

Kesalahan AI yang sering ditemukan mahasiswa:

- Salah menghitung dari tabel yang ditempel ("7 dari 20", padahal 5).
- Mengarang jawaban narasumber atau data yang terdengar masuk akal.
- Flowchart dengan keputusan yang hanya punya satu cabang, atau cabang tanpa label.
- Memakai nama atribut yang tidak ada di model datamu.
- Kode yang lulus untuk contoh biasa tetapi gagal di kasus tepi: input kosong, data dihapus, hari libur.
- Menyebut sumber atau angka statistik yang tidak bisa dicek.

## 3. Contoh pengisian

> [!NOTE]
> Kasus netral **Servis Jam Tangan Pak Darto**. **Data fiktif untuk keperluan pembelajaran.** Contoh ini adalah satu entri fase PTS. Kesalahan AI-nya halus: kodenya berjalan tanpa error dan lulus untuk contoh biasa.

### J03 · Nomor tiket otomatis untuk FW1

**Tanggal:** `<tanggal sesi kerja>`, minggu PTS−1

**Tujuan:** Mendapatkan cara membuat nomor tiket berikutnya untuk FW1, lalu menuliskannya di pseudocode FW1.

**Prompt:**

> (tool AI: `<nama tool>`) Saya membuat aplikasi tiket servis jam untuk kios kecil. Data tiket disimpan di localStorage sebagai array objek dengan atribut noTiket, panggilan, ciriJam. Buatkan fungsi JavaScript buatNoTiket(daftarTiket) yang menghasilkan nomor tiket berikutnya dengan format D-001, D-002, dan seterusnya. Nomor tiket tidak boleh dipakai ulang.

**Ringkasan jawaban AI:** AI memberi fungsi yang mengambil panjang daftar tiket, menambah 1, lalu menambahkan nol di depan. Menurut AI, nomornya "selalu bertambah sehingga tidak akan dipakai ulang".

```js
function buatNoTiket(daftarTiket) {
  const urut = daftarTiket.length + 1;
  return "D-" + String(urut).padStart(3, "0");
}
```

**Penilaian saya:** salah

**Koreksi & alasan:**

Nomor hanya bertambah selama tidak ada tiket yang dihapus. Saya menyalin fungsi dari AI ke file `uji-tiket.js`, menambahkan tiga baris di bawah ini (satu tiket dihapus), lalu menjalankan `node uji-tiket.js`:

```js
let daftar = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];
daftar = daftar.filter((t) => t.noTiket !== "D-002"); // D-002 dihapus (salah input)
console.log(buatNoTiket(daftar)); // nomor baru
```

Output: `D-003`. Nomor itu sudah dipakai jam lain. Di kios, label kertas D-003 masih terikat di jam lama, jadi dua jam berlabel sama: persis masalah jam tertukar di pola P3.

Ada dua cara memperbaiki, dan masing-masing sendirian masih bolong:

- "Nomor terbesar di data + 1": kalau tiket terakhir (D-003) yang dihapus, nomor D-003 keluar lagi.
- Penghitung `nomorTerakhir` yang hanya naik: kalau cadangan JSON diimpor di HP lain, penghitung di HP itu masih 0, jadi nomor D-001 keluar lagi padahal sudah ada di data.

Koreksinya memakai keduanya: nomor baru = yang terbesar di antara `nomorTerakhir` dan nomor di data, ditambah 1. `nomorTerakhir` disimpan di koleksi data yang sama (misalnya koleksi `pengaturan`), supaya ikut terekspor. Saya menjalankan `node koreksi-tiket.js`:

```js
const assert = require("node:assert");

// Versi koreksi: lanjut dari yang terbesar di antara penghitung dan nomor yang ada di data
function nomorDari(noTiket) {
  return Number(noTiket.slice(2)); // "D-017" menjadi 17
}

function buatNoTiket(daftarTiket, nomorTerakhir) {
  let terbesar = nomorTerakhir;
  for (const t of daftarTiket) {
    terbesar = Math.max(terbesar, nomorDari(t.noTiket));
  }
  const urut = terbesar + 1;
  return { noTiket: "D-" + String(urut).padStart(3, "0"), nomorTerakhir: urut };
}

const tiga = [{ noTiket: "D-001" }, { noTiket: "D-002" }, { noTiket: "D-003" }];

// 1. D-002 dihapus
let daftar = tiga.filter((t) => t.noTiket !== "D-002");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 2. Tiket terakhir (D-003) dihapus: nomor D-003 tidak boleh keluar lagi
daftar = tiga.filter((t) => t.noTiket !== "D-003");
assert.strictEqual(buatNoTiket(daftar, 3).noTiket, "D-004");

// 3. Cadangan diimpor di HP lain: penghitung di HP itu masih 0
assert.strictEqual(buatNoTiket(tiga, 0).noTiket, "D-004");

// 4. Lewat 999
assert.strictEqual(buatNoTiket([{ noTiket: "D-999" }], 999).noTiket, "D-1000");
assert.strictEqual(buatNoTiket([{ noTiket: "D-1000" }], 0).noTiket, "D-1001");

console.log("semua uji lulus");
```

Output: `semua uji lulus`. Keempat uji mewakili hapus di tengah, hapus tiket terakhir, impor di HP lain, dan nomor di atas 999. Koreksi ini dipakai di pseudocode FW1 (`04-algorithm.md`) dan menjadi kasus uji U01 di `05-testing.md`.

**Pilar CT:** Evaluation

## 4. Cek sebelum commit

- [ ] Setiap entri punya ketujuh bagian, dengan prompt yang disalin persis.
- [ ] Setiap penilaian `salah` atau `kurang` punya bukti pemeriksaan yang bisa diulang dan menyebut file atau commit tempat koreksinya dipakai.
- [ ] Tabel rekap sesuai dengan isi entri.
- [ ] Menjelang PTS: minimal 5 entri, termasuk 3 kesalahan AI dikoreksi. Menjelang PAS: minimal 3 entri baru, termasuk 1 kesalahan AI baru.

## 5. Isianmu

Semua yang ada di bawah judul ini adalah isianmu, dan hanya bagian ini yang diperiksa dosen. Jangan menghapus judul ini dan jangan menambah bagian baru sesudahnya.

### Rekap

| Fase | Jumlah entri | Kesalahan AI dikoreksi (kode entri) | Pilar CT yang tercakup |
|---|---|---|---|
| PTS | 6 (target minimum: 5) | J01, J03 (target minimum: 3 — kurang 1 koreksi berbukti lagi) | Pattern Recognition, Evaluation, Decomposition, Abstraction, Algorithm Design |
| PAS | `<isi>` | `<isi>` | `<isi>` |

### Fase PTS

Salin blok di bawah ini untuk setiap entri. Nomori berurutan (J01, J02, dan seterusnya) dan lanjutkan nomornya di fase PAS.

#### J01 · Menyusun pertanyaan wawancara sesuai aturan The Mom Test

**Tanggal:** 2026-12-10, minggu PTS−4

**Tujuan:** Membuat daftar pertanyaan wawancara berbasis kejadian nyata (*The Mom Test*) untuk narasumber kasus 98 sebelum melakukan wawancara langsung untuk `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Antigravity) buatkan daftar pertanyaan wawancara sesuai aturan the mom test, sebanyak 5 soal yang sesuai dengan bank kasus yang sudah saya pilih

**Ringkasan jawaban AI:** AI membuatkan daftar pertanyaan wawancara untuk tiga narasumber (`N1` pemilik toko ikan hias, `N2` karyawan/penjaga toko, dan `N3` pemasok/supplier ikan hias) yang berfokus pada pencatatan stok, ikan mati, kepadatan akuarium, dan pengiriman, masing-masing berjumlah 6 pertanyaan (total 18 pertanyaan).

**Penilaian saya:** kurang

**Koreksi & alasan:** Prompt secara eksplisit meminta 5 soal, tetapi hasil AI memberikan 6 soal per narasumber (`N1` soal 1–6, `N2` soal 7–12, dan `N3` soal 13–18). Selain itu, setelah wawancara dilakukan, pertanyaan perlu diseleksi ulang menjadi tepat 5 pertanyaan paling relevan per narasumber sesuai aturan di `docs/01-data-lapangan.md` (menghapus soal ke-4 pada `N1`, soal ke-11 pada `N2`, dan soal ke-15 pada `N3`). Hasil koreksi 5 pertanyaan per narasumber dipakai di `docs/01-data-lapangan.md` bagian `5.3A Narasumber`.

**Pilar CT:** Pattern Recognition

#### J02 · Pemeriksaan kesesuaian README.md tahap kickoff

**Tanggal:** 2026-12-11, minggu PTS−4

**Tujuan:** Memeriksa apakah isi `README.md` bagian 1–3 sudah sesuai dengan aturan kickoff sebelum melanjutkan ke `docs/01-data-lapangan.md`.

**Prompt:**

> (tool AI: Antigravity) periksa file readme.md apakah sudah sesuai

**Ringkasan jawaban AI:** AI memeriksa isi `README.md` bagian 1–3, membandingkannya dengan `git remote` serta checklist di `docs/01-data-lapangan.md` dan bagian Daftar minimum. AI menyatakan bagian 1–3 sudah sesuai untuk tahap kickoff, tetapi memberi catatan bahwa `N3` (pemasok) perlu dipastikan kesesuaiannya dengan contoh peran di `docs/01-data-lapangan.md` serta mengingatkan bagian 5 dan 11 untuk PTS.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada koreksi pada isi pemeriksaan; pengecekan ulang terhadap `README.md` baris 8–41 dan `docs/01-data-lapangan.md` baris 14 mengonfirmasi catatan AI tersebut sesuai dengan isi file di repo.

**Pilar CT:** Evaluation

#### J03 · Pengisian docs/01-data-lapangan.md dari hasil wawancara N1–N3

**Tanggal:** 2026-12-11, minggu PTS−4

**Tujuan:** Mengisi bagian 5 di `docs/01-data-lapangan.md` memakai jalur narasumber (`N1`–`N3`) dengan 5 pertanyaan dan jawaban ringkas per narasumber.

**Prompt:**

> (tool AI: Antigravity) pada bagian data lapangan.md tolong isikan jalur yang dipilih menggunakan narasumber dan isikan juga bagian N1-N3 dengan hasil wawancara yang sudah saya lakukan secara langsung [...] gunakan 5 saja jangan 6 soal dan jawaban, dan untuk jawabannya buat ringkas tetapi tetap sesuai dengan maknanya

**Ringkasan jawaban AI:** AI mengisi `5.1` dengan `A (narasumber)`, menghapus `5.3B Transaksi`, memilih 5 dari 6 pertanyaan untuk `N1`, `N2`, dan `N3` dengan jawaban ringkas serta kutipan langsung, dan menyusun `5.4 Temuan awal` (`TA1`–`TA3`).

**Penilaian saya:** kurang

**Koreksi & alasan:** Setelah diperiksa di file `docs/01-data-lapangan.md`, pada bagian `5.2 Sumber dan izin` (baris 146) masih tersisa teks template `<isi: status izin narasumber, misalnya Izin: ya (lisan)>` dan kolom `Realisasi` di `README.md` baris 39–41 masih tertulis `belum` meskipun data wawancara `N1`–`N3` sudah diisi. Koreksi dilakukan dengan melengkapi izin (`ya (tertulis di chat untuk N1, N2, dan N3)`) pada `docs/01-data-lapangan.md` baris 146 serta mengubah `Realisasi` menjadi `selesai, lihat docs/01` di `README.md` baris 39–41.

**Pilar CT:** Pattern Recognition

#### J04 · Menetapkan Fitur Wajib Kasus 98 sebelum menyusun dekomposisi

**Tanggal:** 2026-12-11, minggu PTS−3

**Tujuan:** Memulai pengisian `docs/02-decomposition.md` dan `docs/03-pattern-abstraction.md` agar sejalan dengan Fitur Wajib bank kasus.

**Prompt:**

> (tool AI: Antigravity) oke eksekusi

**Ringkasan jawaban AI:** AI memeriksa isi `docs/02-decomposition.md` dan `docs/03-pattern-abstraction.md`, lalu mendapati bahwa teks kolom Fitur Wajib dari bank kasus 98 belum ada di repo. Alih-alih menebak butir Fitur Wajib, AI meminta salinan teks Fitur Wajib bank kasus terlebih dahulu.

**Penilaian saya:** benar

**Koreksi & alasan:** Tidak ada kesalahan; pengecekan terhadap `README.md` bagian 5 dan `docs/02-decomposition.md` bagian `5.1` membenarkan bahwa butir Fitur Wajib memang masih berupa placeholder `<isi>` sebelum diberikan.

**Pilar CT:** Decomposition

#### J05 · Penyusunan pohon masalah (`02`) serta pola dan model data (`03`) dari Fitur Wajib Kasus 98

**Tanggal:** 2026-12-11, minggu PTS−2

**Tujuan:** Mengisi bagian Fitur Wajib di `README.md`, pohon masalah di `docs/02-decomposition.md`, serta pola, model data, dan hal yang diabaikan di `docs/03-pattern-abstraction.md`.

**Prompt:**

> (tool AI: Antigravity) Toko ikan hias	Ikan yang mati tidak dicatat dan akuarium terlalu padat, stok di catatan lebih banyak dari ikan yang masih hidup	Data akuarium dan kapasitasnya, catat ikan masuk/terjual/mati per akuarium, peringatan akuarium terlalu padat, tingkat kematian per jenis ikan	Saran pemindahan ikan antarakuarium supaya tidak ada akuarium yang melebihi kapasitas	Stok & inventori

**Ringkasan jawaban AI:** AI memecah kolom Fitur Wajib menjadi empat butir (`FW1`–`FW4`) dan satu `Bonus` di `README.md`, menyusun pohon masalah Mermaid 3 tingkat beserta tabel buktinya di `docs/02-decomposition.md`, serta menurunkan 3 pola (`P1`–`P3`), diagram entitas `AKUARIUM` dan `MUTASI_IKAN`, dan daftar hal yang diabaikan di `docs/03-pattern-abstraction.md`.

**Penilaian saya:** benar

**Koreksi & alasan:** Hasil `FW1`–`FW4` sudah cocok dengan aturan pemisahan koma pada `README.md` baris 68, hitungan pola `P1`–`P3` cocok dengan data wawancara `N1`–`N3` di `docs/01-data-lapangan.md`, dan seluruh atribut pada `AKUARIUM` dan `MUTASI_IKAN` terhubung ke `FW1`–`FW4`, `Bonus`, atau pola. (Menunggu pengecekan lanjutan saat dipakai di `docs/04-algorithm.md`).

**Pilar CT:** Abstraction

#### J06 · Penyusunan flowchart, pseudocode, dan uji tangan di `docs/04-algorithm.md`

**Tanggal:** 2026-12-11, minggu PTS−1

**Tujuan:** Menyusun input/output, flowchart Mermaid, pseudocode, kasus tepi, dan uji tangan untuk seluruh Fitur Wajib (`FW1`–`FW4`) di `docs/04-algorithm.md`.

**Prompt:**

> (tool AI: Antigravity) lanjutkan

**Ringkasan jawaban AI:** AI menyusun bagian `FW1` hingga `FW4` di `docs/04-algorithm.md` yang mencakup input/output berbasis atribut `AKUARIUM` dan `MUTASI_IKAN` dari `03-pattern-abstraction.md`, flowchart Mermaid (`Mulai`, `Selesai`, keputusan bercabang `Ya`/`Tidak`), pseudocode, 8 kasus tepi (`K1`–`K8`), serta uji tangan untuk `FW4`.

**Penilaian saya:** benar

**Koreksi & alasan:** Flowchart memiliki node `Mulai` dan `Selesai`, setiap keputusan memiliki dua cabang berlabel, serta seluruh nama atribut (`idAkuarium`, `namaAkuarium`, `kapasitasMaks`, `jumlahHidup`, `catatanJenis`, `idMutasi`, `tanggal`, `jenisIkan`, `tipeMutasi`, `jumlah`, `keterangan`) konsisten dengan `docs/03-pattern-abstraction.md`.

**Pilar CT:** Algorithm Design

### Fase PAS

Entri setelah rilis `v-pts` ditulis di sini, dengan format yang sama.
