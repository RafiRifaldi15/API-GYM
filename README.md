# API Gym Management

Project tugas kelompok pembuatan REST API menggunakan Python,
FastAPI, dan PostgreSQL.

## Teknologi
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Postman
- Jupyter Notebook

## Database
Nama database: debug_body_gym

Database menggunakan lima tabel:
1. membership_plans
2. trainers
3. members
4. subscriptions
5. attendance

## Endpoint API

### CRUD Members
- POST /members
- GET /members
- GET /members/{member_id}
- PUT /members/{member_id}
- DELETE /members/{member_id}

### Membership Plans
- GET /membership-plans
- GET /membership-plans/{plan_id}

### Member dan Subscription
- GET /members-with-subscriptions
- GET /members-with-subscriptions/{member_id}

## Menjalankan Project
1. Instal library dengan pip install -r requirements.txt.
2. Buat database PostgreSQL bernama debug_body_gym.
3. Jalankan file SQL database.
4. Atur konfigurasi database melalui file .env.
5. Buka API_GYM.ipynb menggunakan Jupyter Notebook.
6. Jalankan setiap cell secara berurutan.
7. Jalankan server API.
8. Pengujian dapat dilakukan melalui Postman.

Alamat API:
http://127.0.0.1:8000

Dokumentasi:
http://127.0.0.1:8000/docs

## Nama Pembuat
Nama Lengkap: [Jandra Hadi Nurkarim]
   NIM: [10123431]

Nama Lengkap: [Muhammad Zidan]
   NIM: [10123441]

Nama Lengkap: [Rafi Hadyan]
   NIM: [10123454]

Nama Lengkap: [Rafi Rifaldi]
   NIM: [10123467]

## Dokumentasi Pengujian
Lihat folder screenshots.
