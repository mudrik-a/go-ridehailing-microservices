# Go Ride-Hailing Microservices

![Status](https://img.shields.io/badge/status-archived%20%2F%20experimental-orange)
![Go](https://img.shields.io/badge/Go-1.22%2B-00ADD8?logo=go)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?logo=docker)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5?logo=kubernetes)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins)

> **Catatan:** Repositori ini berstatus **arsip / eksperimental** dan pengembangannya tidak dilanjutkan hingga selesai sepenuhnya. Meskipun tidak sampai tahap produksi penuh, proyek ini menjadi wadah eksplorasi saya dalam membangun arsitektur *microservices* menggunakan Go Workspace, kontainerisasi Docker, orkestrasi Kubernetes, dan *pipeline* CI/CD Jenkins.

## Gambaran Umum

`go-ridehailing-microservices` adalah backend simulasi platform *multi-service* (ride-hailing, pengiriman/logistik, dan belanja/merchant) yang dipecah menjadi beberapa layanan independen dalam satu monorepo berbasis `go.work`.

## Arsitektur Layanan

Berikut adalah daftar layanan (*microservices*) yang terdapat di dalam repositori ini:

| Layanan | Deskripsi Singkat |
| :--- | :--- |
| `gateway-service` | API Gateway sebagai pintu masuk utama untuk meneruskan permintaan ke layanan lain. |
| `account-service` | Manajemen autentikasi dan data akun pengguna. |
| `location-service` | Pelacakan dan pengelolaan data lokasi (dilengkapi manifest MongoDB). |
| `dispatch-service` | Logika pencocokan dan penugasan pesanan ke pengemudi. |
| `pricing-service` | Kalkulasi tarif dan estimasi harga perjalanan/layanan. |
| `finance-service` | Pengelolaan saldo dompet (*wallet*) dan transaksi (dilengkapi manifest PostgreSQL). |
| `merchant-service` | Manajemen data mitra/toko (*merchant*). |
| `shop-order-service` | Pengelolaan pesanan untuk layanan belanja. |
| `translog-service` | Pencatatan riwayat/log transaksi dan perjalanan. |
| `communication-service` | Layanan komunikasi antar entitas dalam sistem. |
| `reviewrating-service` | Manajemen ulasan dan penilaian (*rating*). |

## Struktur Repositori

Sebagian besar layanan mengikuti pola arsitektur berlapis (*layered architecture*) yang konsisten:

```text
<nama-service>/
├── handler/        # HTTP handler & unit test
├── service/        # Business logic & unit/functional test
├── repository/     # Data access layer & mock
├── model/          # Definisi struct / entitas data
├── k8s/            # Kubernetes manifests (Deployment & Service)
├── Dockerfile      # Konfigurasi build container
├── Jenkinsfile     # Definisi CI/CD pipeline
├── go.mod / go.sum # Dependensi modul Go
└── main.go         # Entry point aplikasi
