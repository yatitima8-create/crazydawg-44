# Catatan Integrasi React dan Laravel API

Dokumen ini berisi catatan praktis untuk menghubungkan frontend React dengan backend Laravel REST API. Fokusnya pada base URL, request pattern, Bearer Token, upload file, sinkronisasi state, dan debugging error umum.

## Gambaran Alur

Pola komunikasi umum:

- React berjalan sebagai client.
- Laravel menyediakan REST API.
- Frontend mengirim request HTTP.
- Backend memvalidasi request, membaca atau menulis database, lalu mengembalikan JSON.
- Frontend mengubah JSON menjadi tampilan dan state UI.

Frontend tidak membaca database langsung. Semua data harus lewat API.

## API Base URL Setup

Simpan URL backend di `.env` frontend:

```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_STORAGE_URL=http://localhost:8000/storage
```

Gunakan di API client:

```jsx
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;
const STORAGE_URL = import.meta.env.VITE_STORAGE_URL;
```

Checklist:

- Restart Vite setelah mengubah `.env`.
- Jangan lupa prefix `VITE_`.
- Jangan hardcode URL backend di banyak komponen.
- Pisahkan URL API dan URL file storage.

## Axios Request Pattern

Contoh API client:

```jsx
import axios from "axios";

const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  headers: {
    Accept: "application/json",
  },
});

api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  return config;
});

export default api;
```

Contoh request:

```jsx
const response = await api.get("/items");
const items = response.data.data;
```

Alternatif dengan `fetch`:

```jsx
const token = localStorage.getItem("token");

const response = await fetch(`${import.meta.env.VITE_API_BASE_URL}/items`, {
  headers: {
    Accept: "application/json",
    Authorization: `Bearer ${token}`,
  },
});

const json = await response.json();
```

## Bearer Token Flow

Alur normal:

- User login.
- Backend mengembalikan token.
- Frontend menyimpan token.
- Setiap request protected mengirim header `Authorization`.
- Backend membaca token dan mengenali user.
- Saat logout, token dihapus di backend dan frontend.

Contoh menyimpan token:

```jsx
async function login(payload) {
  const response = await api.post("/auth/login", payload);

  localStorage.setItem("token", response.data.token);
  localStorage.setItem("user", JSON.stringify(response.data.data));

  return response.data;
}
```

Contoh logout:

```jsx
async function logout() {
  try {
    await api.post("/auth/logout");
  } finally {
    localStorage.removeItem("token");
    localStorage.removeItem("user");
    window.location.href = "/login";
  }
}
```

## Handling Unauthorized Responses

Tambahkan response interceptor:

```jsx
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem("token");
      localStorage.removeItem("user");
      window.location.href = "/login";
    }

    return Promise.reject(error);
  }
);
```

Catatan:

- `401` berarti belum login atau token tidak valid.
- `403` berarti sudah login tetapi tidak punya izin.
- Jangan menampilkan halaman private jika token sudah ditolak backend.

## Mengirim JSON Data

Untuk data biasa, kirim JSON:

```jsx
await api.post("/items", {
  title: form.title,
  description: form.description,
});
```

Laravel akan membaca data lewat:

```php
$validated = $request->validate([
    'title' => ['required', 'string', 'max:120'],
    'description' => ['nullable', 'string'],
]);
```

Checklist JSON:

- Nama field frontend sama dengan validasi backend.
- Header `Accept: application/json` selalu dikirim.
- Untuk axios, `Content-Type: application/json` biasanya otomatis.

## Mengirim Multipart Form Data

Gunakan `FormData` untuk upload file:

```jsx
const formData = new FormData();
formData.append("title", form.title);

if (file) {
  formData.append("image", file);
}

await api.post("/items", formData);
```

Laravel membaca file:

```php
if ($request->hasFile('image')) {
    $path = $request->file('image')->store('uploads', 'public');
}
```

Tips:

- Jangan set manual `Content-Type` saat memakai axios dan `FormData`.
- Pastikan nama field file sama, misalnya `image`.
- Validasi file di backend dengan `image`, `mimes`, atau `max`.
- Cek tab Network browser untuk memastikan payload benar-benar multipart.

## Menampilkan Uploaded Files

Backend sebaiknya mengirim path atau URL file yang jelas.

Contoh jika API mengirim path relatif:

```jsx
function storageUrl(path) {
  if (!path) return "";
  return `${import.meta.env.VITE_STORAGE_URL}/${path}`;
}

<img src={storageUrl(item.image_path)} alt={item.title} />;
```

Jika backend sudah mengirim URL penuh:

```jsx
<img src={item.image_url} alt={item.title} />;
```

Checklist file:

- `php artisan storage:link` sudah dijalankan.
- File tersimpan di disk `public`.
- URL file menggunakan host backend.
- Path tidak mengandung slash ganda seperti `/storage//uploads/file.jpg`.

## Sinkronisasi State Setelah Create, Update, Delete

Setelah create:

```jsx
const response = await api.post("/items", payload);
setItems((current) => [response.data.data, ...current]);
```

Setelah update:

```jsx
const response = await api.put(`/items/${id}`, payload);
setItems((current) =>
  current.map((item) => (item.id === id ? response.data.data : item))
);
```

Setelah delete:

```jsx
await api.delete(`/items/${id}`);
setItems((current) => current.filter((item) => item.id !== id));
```

Alternatif aman:

- Setelah aksi berhasil, panggil ulang endpoint list.
- Cocok jika data punya pagination, filter, atau relasi yang kompleks.
- Lebih sederhana, tetapi request lebih banyak.

## Error Handling di Form

Laravel sering mengembalikan validasi dengan status `422`:

```jsx
try {
  await api.post("/items", form);
} catch (error) {
  if (error.response?.status === 422) {
    setErrors(error.response.data.errors || {});
    return;
  }

  setMessage("Terjadi kesalahan. Coba lagi.");
}
```

Menampilkan error per field:

```jsx
{errors.title && <p className="text-sm text-red-600">{errors.title[0]}</p>}
```

## Debugging Status Error

`401 Unauthorized`

- Token tidak dikirim.
- Token salah atau sudah tidak berlaku.
- Endpoint memakai middleware auth.
- Cek header `Authorization` di tab Network.

`403 Forbidden`

- User login tetapi tidak punya izin.
- Cek policy, gate, atau pengecekan pemilik data.
- Jangan samakan `403` dengan belum login.

`404 Not Found`

- URL endpoint salah.
- Prefix route berbeda.
- Method HTTP salah.
- Data dengan ID tersebut tidak ada.
- Cek `php artisan route:list`.

`422 Unprocessable Content`

- Validasi backend gagal.
- Nama field frontend tidak cocok.
- File terlalu besar atau tipe file tidak valid.
- Tampilkan `error.response.data.errors`.

`500 Server Error`

- Ada error di backend.
- Cek `storage/logs/laravel.log`.
- Cek nama kolom, relasi, migration, dan `$fillable`.
- Aktifkan `APP_DEBUG=true` hanya untuk development.

`CORS Error`

- Origin frontend belum diizinkan.
- Cek `config/cors.php`.
- Pastikan frontend mengarah ke URL backend yang benar.
- Pastikan server Laravel berjalan.

Contoh konfigurasi CORS development:

```php
'paths' => ['api/*', 'sanctum/csrf-cookie'],
'allowed_methods' => ['*'],
'allowed_origins' => ['http://localhost:5173'],
'allowed_headers' => ['*'],
```

## Debugging dengan Browser Network Tab

Hal yang perlu dicek:

- Request URL benar.
- Method benar: `GET`, `POST`, `PUT`, `PATCH`, atau `DELETE`.
- Status response.
- Request headers berisi `Accept` dan `Authorization` jika protected.
- Payload sesuai format JSON atau multipart.
- Response JSON memiliki struktur yang dibaca frontend.

Jika frontend menampilkan data kosong, cek response API dulu sebelum mengubah UI.

## Checklist Sebelum Menjalankan Project

Backend:

- `.env` backend sudah sesuai.
- Database tersedia.
- Migration berhasil.
- Storage link sudah dibuat jika ada upload file.
- Server Laravel berjalan.
- `php artisan route:list` menampilkan endpoint yang dipakai frontend.

Frontend:

- `.env` frontend berisi URL API yang benar.
- Vite sudah direstart setelah perubahan `.env`.
- API client memakai base URL dari env.
- Token tersimpan setelah login.
- Protected request mengirim Bearer Token.
- Error validasi ditampilkan di form.

Integrasi:

- Login menghasilkan token.
- Request protected tidak lagi `401`.
- CRUD data sinkron dengan state UI.
- Upload file memakai `FormData`.
- Gambar/file tampil dari URL backend.
- Status `422` dan `500` sudah bisa dibaca saat debugging.

## Pola Cepat Saat Ada Masalah

Urutan cek yang biasanya paling efisien:

1. Buka tab Network.
2. Cek URL, method, status, dan payload.
3. Cek response JSON.
4. Jika `401`, cek token.
5. Jika `422`, cek nama field dan validasi.
6. Jika `500`, cek log Laravel.
7. Jika UI tidak berubah, cek state setelah request berhasil.
