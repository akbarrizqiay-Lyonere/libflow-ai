# LAPORAN PRAKTIKUM AGENTIC AI
## Praktikum 1, 2, dan 3 — LibFlow AI

**Nama:** Akbar Rizqi Ainul Yaqin  
**Kelas:** 5B  
**Program Studi:** D4 Teknik Informatika  
**Universitas:** Universitas Harkat Negeri  
**Mata Kuliah:** Machine Learning — Agentic AI  
**Repository:** https://github.com/akbarrizqiay-Lyonere/libflow-ai

---

## 1. Pendahuluan

Laporan ini mendokumentasikan pengerjaan Praktikum 1, 2, dan 3 pada Modul Praktikum Agentic AI. Proyek yang digunakan adalah LibFlow AI, aplikasi agen perpustakaan yang menyediakan layanan pencarian dan peminjaman buku, pengecekan pinjaman anggota, serta pemesanan ruang rapat.

Pengembangan dilakukan berdasarkan source code rujukan [kucingcoder/Agentic-AI](https://github.com/kucingcoder/Agentic-AI), kemudian disesuaikan dan dikembangkan pada repository GitHub pribadi.

## 2. Lingkungan Pengembangan

| Komponen | Keterangan |
|---|---|
| Bahasa pemrograman | Python 3.12.10 |
| Dependency manager | uv |
| Framework aplikasi | FastAPI |
| Framework pengujian | pytest |
| Sistem operasi | Windows |
| Proyek | LibFlow AI |

## 3. Praktikum 1 — Pengujian Fitur Dasar

Praktikum pertama dilakukan dengan menjalankan skenario layanan perpustakaan melalui chatbot.

| No. | Skenario pengujian | Hasil |
|---:|---|---|
| 1 | Meminjam buku BK-001 (*Clean Code*) | Peminjaman berhasil dan bukti PDF dibuat. |
| 2 | Mencari buku BK-003 ketika stok kosong | Agen memberi informasi stok kosong dan menawarkan BK-005 serta BK-004 sebagai alternatif. |
| 3 | Booking ruang RM-B pada jadwal yang berbenturan | Sistem mendeteksi konflik jadwal dan memberikan alternatif. |
| 4 | Booking RM-A selama 3 jam | Permintaan masuk antrean persetujuan karena melewati batas otomatis 2 jam. |
| 5 | Peminjaman oleh anggota dengan denda Rp12.000 | Permintaan diarahkan ke proses persetujuan pustakawan. |

**Kesimpulan Praktikum 1:** Pada skenario yang diuji, agen memeriksa ketersediaan dan aturan layanan sebelum transaksi diproses. Permintaan yang membutuhkan otorisasi diarahkan ke proses persetujuan.

## 4. Praktikum 2 — Pengembangan Tools dan Prompt

### 4.1 Latihan 2.1 — Tool `list_my_loans`

Tool `list_my_loans` ditambahkan agar anggota dapat melihat daftar pinjaman berdasarkan NIM.

Perubahan dilakukan dengan:
- Menambahkan skema input `ListMyLoansInput` pada `app/agent/schemas.py`.
- Menambahkan definisi tool dan proses dispatch pada `app/agent/graph.py`.
- Menghubungkan tool dengan fungsi `library_service.list_loans()`.

**Hasil pengujian:** Chatbot berhasil memanggil tool menggunakan NIM `2301002` dan menampilkan pinjaman `LN-SEED01` untuk buku *Hands-On Machine Learning with Scikit-Learn* dengan status `ACTIVE`.

### 4.2 Latihan 2.2 — Eksperimen System Prompt

Aturan system prompt diperbarui agar jawaban agen lebih informatif dan menjelaskan alasan rekomendasi berdasarkan hasil tool.

**Hasil pengujian:** Ketika buku BK-003 tidak tersedia, agen menawarkan BK-005 (*AI Engineering*) dan BK-004 (*Deep Learning*) disertai alasan rekomendasi.

### 4.3 Latihan 2.3 — Tool `get_room_detail`

Tool `get_room_detail` ditambahkan untuk mengambil detail ruang berdasarkan kode ruang. Informasi yang dikembalikan mencakup nama ruang, lantai, kapasitas, dan fasilitas.

**Hasil pengujian:** Pemanggilan untuk RM-A berhasil menampilkan informasi lantai 2, kapasitas 6 orang, serta fasilitas TV 55 inci, whiteboard, AC, dan Wi-Fi.

**Kesimpulan Praktikum 2:** Penambahan tools membantu agen menjawab kebutuhan anggota menggunakan data yang lebih spesifik. Perubahan prompt membantu agen memberikan rekomendasi dengan alasan yang lebih jelas.

## 5. Praktikum 3 — Guardrail, HITL, dan Keandalan

### 5.1 Latihan 3.1 — Human-in-the-Loop (HITL)

Pengujian dilakukan pada dua permintaan yang membutuhkan keputusan pustakawan.

| Kasus | Status awal | Keputusan | Hasil |
|---|---|---|---|
| Booking RM-C selama 3 jam untuk 10 orang | `WAITING_APPROVAL` | Disetujui | Booking tercatat dan bukti PDF tersedia. |
| Peminjaman oleh anggota yang memiliki denda Rp12.000 | `WAITING_APPROVAL` | Ditolak | Permintaan ditolak. |

Parameter `bypass_approval` digunakan dalam proses penyelesaian persetujuan setelah keputusan manusia. Dengan demikian, agen tidak dapat menentukan sendiri untuk melewati proses persetujuan.

### 5.2 Latihan 3.2 — Konfigurasi Batas Durasi Booking

Layanan diubah agar membaca batas durasi dari konfigurasi aplikasi, bukan menggunakan angka tetap.

```python
max_hours = get_settings().max_room_duration_hours

if not bypass_approval and (
    duration > max_hours or member["fine_amount"] > 0
):
    ...
```

**Hasil pengujian:** Ketika konfigurasi sementara diubah menjadi 3 jam, booking RM-A selama 3 jam berhasil diproses. Setelah pengujian, konfigurasi dan aturan dikembalikan ke batas normal 2 jam.

### 5.3 Latihan 3.3 — Guardrail Booking Lebih dari 7 Hari

Konfigurasi `max_booking_days_ahead` ditambahkan dengan nilai 7 hari. Guardrail memeriksa jarak tanggal booking terhadap tanggal saat ini.

**Hasil pengujian:**
- Booking 10 hari ke depan memerlukan persetujuan pustakawan.
- Booking 1 hari ke depan tidak memerlukan persetujuan tambahan selama aturan lainnya terpenuhi.
- Pengujian chatbot untuk booking RM-A tanggal 6 Januari 2027 pukul 09.00–11.00 menghasilkan status `WAITING_APPROVAL`, karena melebihi batas 7 hari.

### 5.4 Latihan 3.4 — Gangguan API dan Idempotensi

**A. Simulasi gangguan API katalog**

Fault pada API katalog diaktifkan. Ketika pengguna mencari buku *Clean Code*, layanan katalog mengembalikan `503 Service Unavailable`.

Hasil pengamatan:
- Tool `search_books` melakukan percobaan ulang.
- Setelah percobaan ulang tetap gagal, agen menyampaikan bahwa layanan katalog sedang mengalami gangguan.
- Aplikasi tetap berjalan dan tidak berhenti karena error tersebut.
- Fault kemudian dinonaktifkan kembali.

**B. Pencegahan transaksi peminjaman ganda**

Permintaan peminjaman BK-001 oleh anggota yang sama dikirim dua kali.

Hasil pengamatan:
- Permintaan pertama membuat transaksi `LN-ABA62A`.
- Permintaan kedua tidak membuat transaksi baru.
- Agen memeriksa pinjaman aktif dan memberi tahu bahwa buku sudah dipinjam.
- Pengujian layanan memastikan pemanggilan ulang mengembalikan `loan_id` yang sama dan `idempotent_replay` bernilai `True`.

**Kesimpulan Praktikum 3:** Guardrail dan HITL membantu memastikan permintaan yang membutuhkan otorisasi ditinjau pustakawan. Penanganan gangguan API dan idempotensi membantu menjaga keandalan layanan dan mencegah transaksi ganda.

## 6. Hasil Pengujian Otomatis

Pengujian otomatis dijalankan menggunakan perintah:

```powershell
uv run pytest -v
```

Hasil aktual dari terminal:

```text
============================= test session starts =============================
platform win32 -- Python 3.12.10, pytest-9.2.0
collecting ... collected 12 items

libflow-ai/tests/test_guardrails.py::test_borrow_guardrail_flags_fine PASSED
libflow-ai/tests/test_guardrails.py::test_borrow_guardrail_allows_clean_member PASSED
libflow-ai/tests/test_guardrails.py::test_booking_guardrail_flags_over_two_hours PASSED
libflow-ai/tests/test_guardrails.py::test_booking_guardrail_allows_two_hours_clean PASSED
libflow-ai/tests/test_latihan.py::test_booking_terlalu_jauh_butuh_persetujuan PASSED
libflow-ai/tests/test_latihan.py::test_booking_besok_lolos PASSED
libflow-ai/tests/test_library_service.py::test_borrow_book_updates_stock_and_is_idempotent PASSED
libflow-ai/tests/test_library_service.py::test_borrow_book_blocked_for_member_with_fine PASSED
libflow-ai/tests/test_library_service.py::test_room_booking_detects_conflict_and_suggests_alternatives PASSED
libflow-ai/tests/test_library_service.py::test_room_booking_idempotent_and_pdf_created PASSED
libflow-ai/tests/test_library_service.py::test_fault_injection_raises_service_unavailable PASSED
libflow-ai/tests/test_library_service.py::test_thread_memory_persists_in_order PASSED

============================= 12 passed in 10.44s =============================
```

### Ringkasan hasil pengujian

| File pengujian | Jumlah tes | Hasil |
|---|---:|---|
| `test_guardrails.py` | 4 | Lulus |
| `test_latihan.py` | 2 | Lulus |
| `test_library_service.py` | 6 | Lulus |
| **Total** | **12** | **12 lulus** |

Seluruh 12 pengujian otomatis yang dijalankan pada sesi tersebut berhasil (`12 passed in 10.44s`).

## 7. File yang Mengalami Perubahan

| File | Perubahan |
|---|---|
| `app/agent/graph.py` | Penambahan definisi dan dispatch tools serta penerusan tanggal booking ke guardrail. |
| `app/agent/guardrails.py` | Penambahan pemeriksaan booking lebih dari batas hari. |
| `app/agent/schemas.py` | Penambahan skema input tools. |
| `app/config.py` | Penambahan konfigurasi batas booking lebih dari 7 hari. |
| `app/services/library_service.py` | Penggunaan konfigurasi untuk batas durasi booking. |
| `tests/test_latihan.py` | Penambahan pengujian booking lebih dari 7 hari. |
| `tests/test_library_service.py` | Pengujian layanan termasuk idempotensi peminjaman. |

## 8. Kesimpulan

Berdasarkan pengerjaan dan pengujian yang tercatat, fitur utama Praktikum 1, 2, dan 3 telah diuji melalui skenario chatbot dan pengujian otomatis. Pengembangan mencakup penambahan tools, penyempurnaan prompt, guardrail, persetujuan pustakawan, penanganan gangguan API, serta pencegahan transaksi peminjaman ganda.

Pengujian otomatis terakhir menunjukkan **12 dari 12 tes berhasil**. Hasil ini merupakan bukti bahwa seluruh tes yang tersedia dan dijalankan pada sesi pengujian tersebut lulus.

## 9. Dokumentasi Screenshot

Screenshot dapat ditambahkan kapan saja. Simpan gambar ke folder `laporan/gambar/`, kemudian tambahkan tautannya di bagian yang sesuai.

Contoh sintaks Markdown:

```markdown
![Hasil pengujian pytest](gambar/hasil-pytest.png)
```
