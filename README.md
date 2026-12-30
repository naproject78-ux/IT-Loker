# Project IT-Loker — Pusat Kolaborasi Tim & Alur Kerja QA

Pusat repository kode, pelaporan bug, *test case*, dan pemantauan jadwal proyek **IT-Loker** untuk seluruh **8 Role Tim** menggunakan akun bersama `naproject78-ux` (**Kickoff: Senin, 18 Januari 2027**).

---

## Akses Cepat Proyek IT-Loker

| Menu Utama | Link Langsung | Kegunaan |
|---|---|---|
| **1. Papan Kerja & Timeline** | [**Buka Project Board & Roadmap**](https://github.com/users/naproject78-ux/projects/3) | Papan harian 7 kolom (*Board*) & jadwal kalender (*Roadmap*) |
| **2. Formulir Lapor Bug & Test Case** | [**Buat Laporan Bug / Test Case**](https://github.com/naproject78-ux/IT-Loker/issues/new/choose) | Formulir otomatis siap isi untuk Quality Assurance |
| **3. Panduan Tim Versi PDF** | [**Buka / Unduh Panduan PDF**](./Panduan_Tim_IT_Loker.pdf) | Dokumen panduan resmi 2 halaman siap cetak / bagikan |

> [!IMPORTANT]
> **Aturan Akun Bersama (`naproject78-ux`):**
> Karena seluruh 8 role menggunakan 1 akun GitHub yang sama, **jangan gunakan kolom `Assignees`**. Gunakan kolom **`Role PIC`** pada setiap kartu untuk menentukan role mana yang sedang bertanggung jawab mengerjakan atau menindaklanjuti kartu tersebut.

---

## 1. Fungsi Sistem yang Digunakan

- **Papan Kanban (7 Kolom):** Memantau status setiap fitur dan bug secara transparan tanpa harus menanyakan progres satu per satu di grup chat.
- **Kolom `Role PIC` (8 Role):** Pengganti *Assignees* (`IT Project Manager`, `Marketing Analyst`, `System Analyst`, `UI/UX Designer`, `Software Engineer`, `ML Engineer`, `DevOps Engineer`, `Quality Assurance`).
- **Tag `Priority`:** Penanda tingkat kepentingan (`Urgent`, `High`, `Medium`, `Low`). Seluruh bug bertanda `Urgent` dan `High` wajib selesai sebelum rilis *Production*.
- **Tab `Roadmap`:** Garis waktu kalender siklus 4 minggu (**18 Januari – 12 Februari 2027**).
- **Formulir Otomatis QA:** Memastikan setiap laporan bug memiliki langkah reproduksi, ekspektasi, hasil aktual, dan bukti *screenshot* yang jelas.

---

## 2. Diagram Alur Pergerakan Kartu (7 Kolom)

```mermaid
flowchart LR
    A["1. To Do (Tugas Baru)"] --> B["2. In Progress (PIC: Engineer / DevOps)"]
    B -->|"Sudah Deploy ke Staging + Ubah Role PIC ke QA"| C["3. Ready to Test (PIC: Quality Assurance)"]
    C -->|"Lolos Uji QA"| F["6. Done (Selesai & Aman)"]
    C -->|"Ditemukan Error + Ubah Role PIC ke Engineer"| D["4. Bug / Need Fix (PIC: Engineer Terkait)"]
    D -->|"Sudah Diperbaiki di Staging + Ubah Role PIC ke QA"| E["5. Retest (PIC: Quality Assurance)"]
    E -->|"Masih Error"| D
    E -->|"Sudah Aman"| F
```

| Kolom | Role PIC Utama | Keterangan |
|---|---|---|
| **Notes** | `Semua Tim (8 Role)` | Kartu patokan permanen: kumpulan link Server Staging, Figma UI/UX, PRD System Analyst, Akun Testing, & SOP. |
| **To Do** | Sesuai pembagian PM | Daftar fitur/pekerjaan yang sudah direncanakan namun belum mulai dikerjakan. |
| **In Progress** | `Software` / `ML` / `DevOps` | Fitur sedang di-coding, model AI sedang dibangun, atau server sedang disiapkan. |
| **Ready to Test** | **`Quality Assurance`** | Fitur **sudah selesai dan sudah naik ke Server Staging**, siap diuji oleh QA. |
| **Bug / Need Fix** | Engineer terkait | Ditemukan bug oleh QA lengkap dengan langkah error & bukti screenshot. |
| **Retest** | **`Quality Assurance`** | Bug sudah diperbaiki Engineer di Staging dan siap dites ulang oleh QA. |
| **Done** | `Quality Assurance` / `PM` | Sudah diverifikasi oleh QA di Staging dan dinyatakan aman. |

---

## 3. Tutorial Pemakaian Harian per Role

### A. Software Engineer, ML Engineer & DevOps Engineer
1. **Mulai Kerja:** Filter kartu berdasarkan `Role PIC` kalian, lalu geser kartu dari `To Do` ke **`In Progress`**.
2. **Khusus DevOps Engineer:** Siapkan URL **Server Staging** khusus pengujian dan catat link-nya pada kartu `[Info IT-Loker]` di kolom `Notes`.
3. **Menyerahkan Fitur ke QA:** Pastikan kode sudah di-*push* ke repo `IT-Loker` dan **sudah aktif di Server Staging**, lalu geser kartu ke **`Ready to Test`** dan ubah **`Role PIC` → `Quality Assurance`**.
4. **Memperbaiki Bug:** Cek kartu di **`Bug / Need Fix`**. Setelah diperbaiki di Staging, **jangan langsung geser ke `Done`**—geser ke **`Retest`** dan kembalikan **`Role PIC` → `Quality Assurance`**.

### B. Quality Assurance (QA)
1. **Cek Antrean Uji:** Periksa kartu dengan `Role PIC: Quality Assurance` pada kolom **`Ready to Test`** dan **`Retest`**.
2. **Buat Test Case:** Buka [Form Issue Baru](https://github.com/naproject78-ux/IT-Loker/issues/new/choose) → pilih **Test Case Fitur IT-Loker (QA)** untuk mencatat skenario positif & negatif berdasarkan PRD dan Figma.
3. **Eksekusi Testing:** Uji fungsi web (Pelamar, HRD/Perusahaan, Admin), akurasi/kecepatan API ML, tampilan Desktop & HP, serta cek tab `F12 Console & Network`.
4. **Keputusan QA:**
   - **Lolos tanpa masalah:** Geser kartu ke **`Done`**. *(Hanya QA yang menggeser kartu fitur/bug ke `Done`).*
   - **Ditemukan error:** Buat laporan lewat **Laporan Bug IT-Loker (QA)**, lampirkan screenshot, letakkan di **`Bug / Need Fix`**, dan pilih **`Role PIC`** Engineer terkait.

### C. IT Project Manager (PM)
1. **Membuat Tugas:** Klik `+ Add item` di kolom `To Do`, isi Judul, `Role PIC`, `Priority`, `Start Date`, dan `Target Date`.
2. **Evaluasi Jadwal & Go-Live:** Pantau progres mingguan di tab **`Roadmap`**. Pastikan kolom `Bug / Need Fix` bersih dari bug `Urgent` & `High` serta telah mendapat *Sign-off* QA sebelum rilis ke *Production*.

### D. System Analyst, UI/UX Designer & Marketing Analyst
1. **Menaruh Link Acuan:** Edit kartu `[Info IT-Loker]` di kolom `Notes` untuk menempelkan link dokumen **PRD/Flowchart** (System Analyst) dan link **Figma** (UI/UX Designer).
2. **Klarifikasi & Validasi:** Jika ada kartu dengan `Role PIC` role kalian, tulis jawaban/konfirmasi pada komentar kartu lalu kembalikan `Role PIC` ke QA/Engineer. Di Minggu ke-4, Marketing Analyst bersama QA memvalidasi halaman kampanye & *event tracking*.

---

## 4. Timeline Siklus 4 Minggu (18 Januari – 12 Februari 2027)

| Minggu | Tanggal | Role Fokus Utama | Target Kegiatan |
|---|---|---|---|
| **Minggu 1** | `18 – 22 Jan 2027` | IT PM, Marketing, System Analyst, UI/UX, QA | Kickoff proyek, penyusunan PRD/alur fitur, desain wireframe/Figma, rencana server Staging, & pemahaman alur oleh QA. |
| **Minggu 2** | `25 – 29 Jan 2027` | DevOps, Software Eng, ML Eng, QA | Penyalaan URL Staging & CI/CD (DevOps), coding Web/API & model rekomendasi ML, serta penyusunan *Test Case* & akun dummy (QA). |
| **Minggu 3** | `1 – 5 Feb 2027` | **QA**, Software Eng, ML Eng, UI/UX, DevOps | Pengujian menyeluruh di Staging (`Ready to Test`), pelaporan bug (`Bug / Need Fix`), perbaikan bug, & pengujian ulang (`Retest`). |
| **Minggu 4** | `8 – 12 Feb 2027` | **QA**, IT PM, DevOps, Marketing Analyst | Penuntasan seluruh bug `Urgent`/`High`, *QA Sign-off*, deploy ke *Production* (DevOps), *Smoke Test* 15 menit, & validasi tracking Marketing. |
