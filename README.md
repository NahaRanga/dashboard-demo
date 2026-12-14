# Dashboard Demo: monitoring sales & akuisisi (data sintetis)

Dua dashboard monitoring yang saya bangun ulang dari pekerjaan sehari-hari sebagai Data Analyst, dengan **data dummy/sintetis**. Nama nasabah, sales, cabang, dan angka semuanya fiktif.

Dibuat oleh **Panji Muhammad** · [panjimuhammad.com](https://panjimuhammad.com) · [LinkedIn](https://www.linkedin.com/in/panji-muhammad)

## 1. Activity Sales

![Dashboard Activity Sales](screenshot/demo-activity-sales.jpg)

Memantau aktivitas tim sales (visit, demo produk, follow up, presentasi) dan pipeline proyek per nasabah.

- Aktivitas per minggu, per sales, per wilayah, dan per jenis aktivitas
- Pipeline project per tahap, per PIC sales, dan riwayat update progres
- Tambah aktivitas/project, koreksi nama nasabah, hapus & pulihkan data, lengkap dengan riwayat perubahan (di demo ini tersimpan di `localStorage` browser)
- Filter dan unduh data ke Excel (SheetJS)

Kode: [`activity-sales/index.html`](activity-sales/index.html) · Live: [panjimuhammad.com/demo/activity-sales/](https://panjimuhammad.com/demo/activity-sales/)

## 2. Akuisisi Pengguna Aplikasi

![Dashboard Akuisisi](screenshot/demo-akuisisi.jpg)

Memantau berapa nasabah giro eksisting yang berhasil diajak memakai aplikasi cash management, dibanding target per region.

- Realisasi vs target nasional dan per region, dengan peringkat
- Peringkat RM (relationship manager) berdasarkan nasabah yang berhasil diakuisisi
- Daftar nasabah prioritas yang belum memakai aplikasi, untuk ditindaklanjuti
- Unduh tabel ke Excel

Kode: [`akuisisi/index.html`](akuisisi/index.html) · Live: [panjimuhammad.com/demo/akuisisi/](https://panjimuhammad.com/demo/akuisisi/)

## Teknis

- Satu file HTML per dashboard: HTML, CSS, dan JavaScript murni, tanpa framework dan tanpa library chart.
- Data sintetis ditanam sebagai JSON di dalam file, dibuat dengan script Python (acak dengan seed tetap).
- Versi aslinya di kantor membaca data dari Excel dan Cloudflare D1; versi demo ini berdiri sendiri, cukup buka `index.html` di browser.

## Menjalankan

Buka `activity-sales/index.html` atau `akuisisi/index.html` langsung di browser. Tidak perlu server atau instalasi.
