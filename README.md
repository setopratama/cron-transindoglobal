# Transindo WhatsApp Cron

Repository ini berisi scheduler berbasis **GitHub Actions** untuk menjalankan endpoint cron Transindo secara otomatis setiap 10 menit.

## Endpoint yang dijalankan

Workflow memanggil dua endpoint berikut secara berurutan:

| Urutan | Endpoint | Fungsi |
|---|---|---|
| 1 | `https://transindo.somatechno.com/api/cron/sendwa-job` | Memproses antrean/job pengiriman WhatsApp |
| 2 | `https://transindo.somatechno.com/api/cron/sendwa-direct` | Menjalankan pengiriman WhatsApp langsung |

> **Catatan:** Penjelasan fungsi di atas mengikuti nama endpoint. Detail proses internal tetap ditentukan oleh aplikasi API Transindo.

## Jadwal

Workflow berada di:

`.github/workflows/transindo-cron.yml`

Jadwal otomatis menggunakan cron expression:

```cron
3,13,23,33,43,53 * * * *
```

Artinya workflow dijadwalkan berjalan setiap 10 menit, di menit 03, 13, 23, 33, 43, dan 53. Menit :00 sengaja dihindari karena di jam ramai GitHub sering menunda atau melewatkan jadwal.

GitHub Actions menggunakan zona waktu **UTC** untuk jadwal cron. Karena selisih UTC dan WIB tepat 7 jam, batas menitnya tetap sama di zona waktu Indonesia.

## Urutan proses

1. GitHub Actions memulai workflow sesuai jadwal.
2. Workflow mengirim HTTP GET ke endpoint `sendwa-job`, lalu `sendwa-direct` (tetap dipanggil walaupun yang pertama gagal).
3. Setiap endpoint dianggap berhasil pada respons HTTP status 2xx.
4. Jika gagal, status dan isi response (maks 1000 karakter) dicetak ke log Actions untuk memudahkan pelacakan.

Setiap request memiliki batas waktu koneksi 15 detik dan batas waktu total 60 detik.

**Retry** hanya dilakukan jika koneksi gagal (DNS gagal atau koneksi ditolak), maksimal 3 percobaan. Jika server sudah membalas (termasuk HTTP 500) atau request timeout, request **tidak** diulang agar WhatsApp tidak terkirim dobel.

## Menjalankan secara manual

1. Buka tab **Actions** pada repository GitHub.
2. Pilih workflow **Transindo WhatsApp Cron**.
3. Klik **Run workflow**.
4. Pilih branch `main`, lalu jalankan workflow.

## Memantau hasil eksekusi

Buka tab **Actions**, pilih workflow **Transindo WhatsApp Cron**, lalu pilih salah satu run untuk melihat status dan log masing-masing step.

- **Success:** kedua endpoint merespons dengan status HTTP 2xx.
- **Failure:** salah satu request gagal atau menghasilkan status selain 2xx. Periksa log step terkait.

## Persyaratan dan perhatian operasional

- Repository harus memiliki GitHub Actions yang aktif.
- Endpoint harus menerima metode HTTP GET.
- Pastikan pemanggilan berulang setiap 10 menit aman untuk aplikasi backend.
- Backend sebaiknya memiliki mekanisme idempotensi, locking, atau pencegahan pemrosesan ganda agar job yang sama tidak diproses berulang.
- GitHub Actions adalah scheduler berbasis layanan cloud, bukan scheduler real-time. Eksekusi dapat terlambat dan jadwal dapat terpengaruh antrean atau pembatasan GitHub.
- Jangan menambahkan token, password, atau kredensial API ke file workflow maupun README.

## Autentikasi (X-Cron-Token)

Setiap request mengirim header `X-Cron-Token` yang nilainya diambil dari GitHub Actions Secret `CRON_TOKEN`.

1. Buka **Settings → Secrets and variables → Actions → New repository secret**.
2. Name: `CRON_TOKEN`, Secret: token yang sama dengan yang dicek oleh backend Laravel.
3. Jika secret kosong, workflow langsung gagal dengan pesan error agar mudah terdeteksi.

Backend harus menolak request (HTTP 401) jika header `X-Cron-Token` tidak cocok.

## Struktur repository

```text
cron-transindoglobal/
└── .github/
    └── workflows/
        └── transindo-cron.yml
```

---

Dikelola melalui GitHub Actions untuk otomasi pemanggilan cron API Transindo.
