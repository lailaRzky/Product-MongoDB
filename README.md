## Cara Menjalankan

### 1. Install dependencies
```bash
npm install
```

### 2. Konfigurasi .env
Buat file `.env` di root proyek:
```
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/productsdb?retryWrites=true&w=majority
PORT=3000
```

### 3. Jalankan aplikasi
```bash
npm run start:dev
```

## Endpoint API

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| POST | /products | Tambah produk baru |
| GET | /products | Ambil semua produk |
| GET | /products/:id | Ambil produk by ID |
| GET | /products/search?q=keyword | Cari produk by nama |
| PUT | /products/:id | Update produk |
| DELETE | /products/:id | Hapus produk |

## Contoh Request

### POST /products
```json
{
  "name": "Sherlock Holmes",
  "price": 90000,
  "description": "Detektif konsultan paling ikonik di dunia dengan kisah legendaris",
  "category": "Buku",
  "stock": 8
}
```

## Teknologi
- NestJS
- MongoDB Atlas
- Mongoose ODM
- TypeScript

## Struktur Proyek
```
nestjs-products-crud/
├── src/
│   ├── app.module.ts
│   ├── main.ts
│   └── products/
│       ├── products.module.ts
│       ├── products.controller.ts
│       ├── products.service.ts
│       ├── schemas/
│       │   └── product.schema.ts
│       └── dto/
│           ├── create-product.dto.ts
│           └── update-product.dto.ts
├── package.json
├── tsconfig.json
├── tsconfig.build.json
└── nest-cli.json
```
