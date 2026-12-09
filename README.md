# Transindo WhatsApp Cron

Repository ini berisi scheduler berbasis **GitHub Actions** untuk menjalankan endpoint cron Transindo secara otomatis setiap 5 menit.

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
*/5 * * * *
```

Artinya workflow dijadwalkan berjalan setiap 5 menit (misalnya menit 00, 05, 10, 15, dan seterusnya).

GitHub Actions menggunakan zona waktu **UTC** untuk jadwal cron. Karena intervalnya setiap 5 menit, batas menitnya tetap sama di zona waktu Indonesia.

## Urutan proses

1. GitHub Actions memulai workflow sesuai jadwal.
2. Workflow mengirim HTTP GET ke endpoint `sendwa-job`.
3. Workflow memeriksa status HTTP dari request pertama.
4. Workflow mencoba endpoint `sendwa-direct` setelahnya, termasuk ketika request pertama gagal.
5. Setiap endpoint dianggap berhasil pada respons HTTP status 2xx. Kegagalan request atau status non-2xx akan ditandai sebagai kegagalan step.

Setiap request memiliki batas waktu koneksi 15 detik dan batas waktu total 60 detik. Isi response body tidak dicetak ke log Actions.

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
- Pastikan pemanggilan berulang setiap 5 menit aman untuk aplikasi backend.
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
