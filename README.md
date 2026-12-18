# Laporan Week 13 - Dependensi, Build Reproducible, Docker & CI/CD

Repositori ini merangkum hasil **Latihan 5** (perbandingan instalasi Express dan *multi-stage Docker build*), **Latihan 6** (pipeline GitHub Actions), serta **Studi Kasus 1-3** dalam satu dokumen.

---

## Ringkasan Environment

- **OS:** Windows (Docker Desktop v4.103.0/LinuxKit VM)
- **Node.js Host:** `v24.19.0`
- **Node.js Container:** `node:20.11.1-alpine`
- **npm Host:** `11.17.0`
- **Docker:** `Docker version 29.10.2, build 57d3ebd`
- **Audit Lokal Repo (`npm audit`):** `found 0 vulnerabilities`

---

## Latihan 5 - Perbandingan Instalasi Express & Multi-Stage Docker Build

### 1. Tujuan

Menguji konsistensi resolusi dependensi Express (`npm ci` vs `npm install` dengan dan tanpa lockfile), membangun image *multi-stage* Docker dengan tag `1.0.0` dan `1.0.1`, membandingkan ukuran image, serta mendokumentasikan kendala *runtime* lokal.

### 2. Perbandingan Instalasi Express

- **Konfigurasi awal**
  - `package.json` menggunakan `express: "^4.18.2"`.
  - Tanda `^` mengizinkan versi `4.x` yang lebih baru, dimulai dari `4.18.2`.
  - Setelah `package-lock.json` dihapus, `npm ls express` menunjukkan `express@4.22.3`.

- **Hasil instalasi**
  - `npm ci` dijalankan dua kali dengan lockfile yang sama.
  - Perbandingan SHA-256 pada direktori `node_modules` menghasilkan **IDENTIK**.
  - `npm install` saat lockfile masih ada menghasilkan hash yang sama dengan hasil pembanding.
  - Setelah `node_modules` dan `package-lock.json` dihapus, `npm install` memilih `express@4.22.3` berdasarkan rentang versi di `package.json`.
  - `npm ls --all --parseable` menghasilkan **69 baris** pada instalasi awal.

- **Catatan dan tindak lanjut**
  - Percobaan `npm install` pertama gagal karena `package.json` kosong atau tidak terbaca sebagai JSON valid.
  - Laporan audit berubah dari **7 kerentanan** menjadi **0** setelah instalasi tanpa lockfile.
  - Perubahan audit tersebut terjadi bersamaan dengan perubahan *dependency tree* dan bukan bukti tersendiri bahwa seluruh dependensi baru lebih aman.
  - Pengujian dengan versi eksak `"4.18.2"` belum tercatat.
  - Untuk mengujinya, ubah versi Express menjadi `"4.18.2"` tanpa tanda `^`, hapus `package-lock.json`, jalankan `npm install`, lalu verifikasi dengan `npm ls express`. Dependensi *transitive* tetap dapat berbeda.

### 3. Langkah dan Perintah Docker

```bash
docker build -t latihan-app:1.0.0 .
docker build -t latihan-app:1.0.1 .
docker images | findstr latihan-app
docker rm -f latihan
docker ps -a
```

### 4. Perbandingan Image

| Tag | Image ID | Size | Delta | Catatan |
|---|---|---:|---:|---|
| `latihan-app:1.0.0` | `ead5c5f1c232` | `206MB` | `49MB` | Image awal, build `14/14 FINISHED` |
| `latihan-app:1.0.1` | `8cd59429a157` | `206MB` | `49MB` | Rebuild `9.3s`; konteks `99.55 kB` menjadi `99.82 kB`; `COPY . .` tanpa cache |

### 5. Kesimpulan dan Kendala

#### Kesimpulan

- Proses *multi-stage build* menggunakan `node:20.11.1-alpine` berhasil dijalankan hingga tuntas pada kedua versi image.
- Tahap `builder` menggunakan `npm ci --omit=dev`.
- Tahap `runner` hanya menyalin artefak produksi yang diperlukan.
- Perbandingan image menunjukkan ukuran akhir yang konsisten sebesar **206 MB**.
- Ukuran konteks build berubah dari `99.55 kB` menjadi `99.82 kB`, sehingga langkah `COPY . .` pada versi `1.0.1` memicu *rebuild*.
- Pembersihan lingkungan telah selesai dilakukan dengan `docker rm -f latihan`, dan `docker ps -a` kembali kosong.

#### Kendala dan Analisis Teknis

- Pengujian *runtime* dan akses `http://localhost:3000` tidak dapat diselesaikan.
- Container `latihan` tertahan pada status `created` dan tidak bertransisi ke status `running`.
- Hasil pemeriksaan container menunjukkan:
  - `Pid: 0`
  - `StartedAt: 0001-01-01T00:00:00Z`
  - `OOMKilled: false`
- Kemunculan sinyal `SIGTERM` dan `SIGINT` pada proses *start* serta hasil `docker inspect` menunjukkan kemungkinan hambatan pada lapisan *daemon* atau VM LinuxKit Docker Desktop v4.103.0 di Windows.
- Alokasi awal memori VM adalah **2048 MiB**.
- Mitigasi yang telah dicoba:
  - Menghapus dan membuat ulang container.
  - Memeriksa `docker info` dan `docker inspect`.
  - Meninjau pengaturan *VM resources* pada Docker Desktop.
  - Membersihkan container yang tidak digunakan.
- Hambatan tersebut tidak menunjukkan bahwa `Dockerfile`, `docker-entrypoint.sh`, atau kode aplikasi pada `index.js` bermasalah.
- Untuk pengujian *runtime* penuh di kemudian hari, disarankan meninjau kembali stabilitas *engine* Docker Desktop dan alokasi memori VM.

---

## Latihan 6 - CI/CD dengan GitHub Actions

### Workflow `.github/workflows/ci.yml`

Pipeline terdiri atas 4 job berantai pada `ubuntu-latest`:

1. `syntax-check`
2. `dockerfile-lint`
3. `docker-build`
4. `smoke-test`

Node.js `20.11.1` digunakan untuk memverifikasi sintaks `index.js`, struktur *multi-stage* `Dockerfile`, build image, dan *smoke test* HTTP `200` dengan respons `OK`.

### Perintah Push dan Uji Kegagalan

```bash
git remote add origin https://github.com/<username>/latihan-dependensi-build.git
git branch -M main
git add .github/workflows/ci.yml Dockerfile index.js
git commit -m "feat: add CI pipeline"
git push -u origin main
```

- **Uji gagal:** ubah `index.js` menjadi *syntax error*, lalu push. Job `syntax-check` gagal dan job berikutnya akan dilewati (`skipped`).
- **Pemulihan:** kembalikan `index.js` ke kondisi yang benar, lalu push kembali. Seluruh job akan kembali berhasil.

---

## Studi Kasus

### Studi Kasus 1 - Dependency Hell

**Skenario:** `Service A` menggunakan `libX@1.x` dan `Service B` menggunakan `libX@2.x`.

1. **Tujuan:** Menjalankan kedua service di satu server tanpa konflik *runtime*.
2. **Langkah:**
   - Cek dependensi melalui `npm ls libX` pada masing-masing service.
   - Gunakan isolasi container dengan `Dockerfile` dan port terpisah.
   - Contoh pemetaan port:
     - Service A: `3001:3000`
     - Service B: `3002:3000`
   - Letakkan reverse proxy di depan kedua container jika diperlukan.
   - Dokumentasikan strategi di `docs/dependencies.md`.
3. **Analisis dan trade-off:**
   - Menghindari bentrok *runtime* dan memudahkan rilis independen.
   - Trade-off adalah tambahan penggunaan memori dan ruang disk untuk setiap container, sebagaimana tercermin pada image sekitar `206MB` di Latihan 5.

### Studi Kasus 2 - Build Tidak Reproducible

**Masalah:** Module tidak ditemukan pada build CI meskipun build lokal berhasil.

1. **Tujuan:** Menyamakan hasil build antara lingkungan lokal dan CI.
2. **Diagnosis dan perbaikan 5 langkah:**
   1. Cek keberadaan lockfile dengan `git ls-files | grep lock`.
   2. Ganti `npm install` dengan `npm ci`.
   3. Tambahkan `.nvmrc` dan gunakan `node-version-file` pada workflow untuk menutup selisih Node.js host `v24.19.0` dan image `20.11.1-alpine`.
   4. Gunakan *cache key* berdasarkan hash lockfile.
   5. Selaraskan variabel *environment* antara lokal dan CI.
3. **Analisis:** Determinisme bergantung pada lockfile, versi runtime yang terpin, dan strategi *cache invalidation*.
4. **Bukti pendukung:** `env-check.txt`

### Studi Kasus 3 - Dependensi Usang dan Rentan

**Simulasi:** 12 temuan, dengan 3 temuan berstatus *critical*.

1. **Tujuan:** Menangani kerentanan secara bertahap tanpa menjalankan `npm audit fix --force` secara membabi buta.
2. **Klasifikasi dan rencana:**
   - Kelompokkan temuan berdasarkan *severity*.
   - Bedakan dependensi *direct* dan *transitive* menggunakan `npm ls <paket>`.
   - Buat branch terpisah: `fix/security-audit`.
   - Jalankan `npm audit fix` untuk pembaruan yang tidak bersifat *breaking* dan lakukan pengujian.
   - Lakukan upgrade *breaking* setelah memeriksa *changelog* dan menjalankan regresi penuh.
   - Aktifkan Dependabot atau Renovate.
   - Catat perubahan pada `CHANGELOG.md` dan pull request.
3. **Bukti aktual repositori:** `npm audit` menghasilkan `found 0 vulnerabilities`.
4. **Bukti pendukung:** `audit-report.txt`
