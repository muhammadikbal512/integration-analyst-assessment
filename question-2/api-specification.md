- API Overview
| Komponen | Detail |
|--------|--------|
| API Name | Loan Application API |
| Method | POST |
| Endpoint | `/api/v1/loan-applications` |
| Content-Type | `application/json` |
| Authorization | Bearer Token |
| Function | Mengirim pengajuan pinjaman dari aplikasi mobile ke backend system |

-- TUJUAN API --
API ini digunakan untuk menerima pengajuan pinjaman online dari pengguna mobile application. Data yang dikirim akan diproses oleh backend untuk dilakukan validasi pengecekan kelayakan customer untuk pinjaman dana sebelum diteruskan ke proses selanjutnya.

- Request API
POST /api/v1/loan-applications

HEADERS
Authorization: Bearer <access_token>
Content-Type: application/json
X-Request-ID: REQ-20261203-001
Idempotency-Key: LOAN-USER123-001

Request Body
{
  "userId": "USR001",
  "loanProduct": "PERSONAL_LOAN",
  "loanAmount": 5000000,
  "tenor": 6,
  "bankAccount": {
    "bankCode": "BCA",
    "accountNumber": "1234567890",
    "accountName": "Muhammad Iqbal"
  }
}


Parameters
| Parameter | Type | Description |
|--------|--------|--------|
| userId | String | ID pengguna yang mengajukan pinjaman |
| loanProduct | String | Jenis produk pinjaman |
| loanAmount | Number | Nominal pinjaman |
| tenor | Integer | Jangka waktu pinjaman dalam bulan |
| bankCode | String | Kode bank tujuan pencairan |
| accountNumber | String | Nomor rekening tujuan |
| accountName | String | Nama pemilik rekening |


- Response API
HTTP Status 200 : Success Created
{
  "success": true,
  "message": "Loan application submitted successfully",
  "data": {
    "applicationId": "LN202612030001",
    "userId": "USR001",
    "loanAmount": 5000000,
    "tenor": 6,
    "status": "SUBMITTED",
    "submittedAt": "2026-12-03T14:00:00+07:00"
  }
}

HTTP Status 400 : Bad Request
{
  "success": false,
  "message": "Invalid request data",
  "errorCode": "INVALID_PARAMETER",
  "details": [
    {
      "field": "loanAmount",
      "message": "Loan amount must be greater than zero"
    }
  ]
}


HTTP Status Code
| Status Code | Description |
|--------|--------|
| 201 | Pengajuan pinjaman berhasil diterima |
| 400 | Format atau parameter request tidak valid |
| 401 | User belum terautentikasi |
| 403 | User tidak memiliki akses |
| 500 | Internal server error |
| 503 | Service sedang tidak tersedia |


-- Integration Flow
```mermaid
%%{init: {"flowchart": {"wrappingWidth": 500}}}%%
%% Integration Flow
flowchart TD
    S1("<b>1. Mobile Application</b><br/>User mengisi dan mengirim formulir pengajuan pinjaman"):::blueCard
    S2("<b>2. API / Backend Service</b><br/>Menerima request dan melakukan validasi data"):::blueCard
    S3("<b>3. Credit Scoring System</b><br/>Melakukan pengecekan kelayakan dan penilaian kredit"):::blueCard
    S4("<b>4. Core Banking System</b><br/>Mendukung proses pencatatan pinjaman dan pencairan setelah disetujui"):::greenCard
    S5("<b>5. Response to Mobile Application</b><br/>Mengirimkan application ID dan status pengajuan kepada pengguna"):::greenCard

    S1 --> S2 --> S3 --> S4 --> S5

    classDef blueCard fill:#e8f0fe,stroke:#c5d9f7,stroke-width:5px,color:#1f2328
    classDef greenCard fill:#e6f4ea,stroke:#bfe2ca,stroke-width:1px,color:#1f2328
```

-- Business Process
1. User melakukan login ke aplikasi mobile.
2. User mengisi formulir pengajuan pinjaman.
3. Mobile application mengirimkan data pengajuan melalui API.
4. Backend melakukan validasi terhadap data yang diterima.
5. Sistem melakukan pengecekan kelayakan melalui Credit Scoring System.
6. Jika memenuhi kriteria, pengajuan diteruskan ke proses persetujuan.
7. Setelah pengajuan disetujui, sistem berkoordinasi dengan Core Banking System untuk proses pencairan dana.
8. Status pengajuan dikirimkan kembali ke mobile application.


-- Error Handling
- Menggunakan HTTPS untuk mengamankan komunikasi antar-sistem.
- Menggunakan Bearer Token untuk autentikasi.
- Melakukan validasi setiap parameter yang diterima.
- Menggunakan Request ID untuk mempermudah tracing transaksi ketika terjadi kendala integrasi.
- Mencatat aktivitas dan error pada sistem logging seperti Kibana untuk kebutuhan monitoring dan troubleshooting.