# Catatan Frontend React

Dokumen ini berisi catatan cepat untuk membangun frontend React yang terhubung ke REST API. Fokusnya pada pola yang sering dipakai saat membuat aplikasi dengan autentikasi, protected route, CRUD data, upload file, dan tampilan responsif.

## Struktur Project

Contoh struktur yang mudah dirawat:

```txt
src/
  api/
    client.js
  components/
    Navbar.jsx
    Loading.jsx
    EmptyState.jsx
  layouts/
    AppLayout.jsx
    AuthLayout.jsx
  pages/
    Login.jsx
    Register.jsx
    Dashboard.jsx
    DataList.jsx
    DataDetail.jsx
    DataForm.jsx
  routes/
    ProtectedRoute.jsx
  hooks/
    useAuth.js
  utils/
    format.js
  main.jsx
  App.jsx
```

Tips:

- Pisahkan halaman, komponen kecil, API client, dan helper.
- Simpan konfigurasi request di satu tempat.
- Hindari menulis ulang logic token di setiap halaman.
- Gunakan nama file yang menggambarkan fungsi, bukan detail sementara.

## Routing

Gunakan `react-router-dom` untuk memisahkan halaman publik dan halaman yang butuh login.

```jsx
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import ProtectedRoute from "./routes/ProtectedRoute";
import Login from "./pages/Login";
import Dashboard from "./pages/Dashboard";
import DataDetail from "./pages/DataDetail";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />
        <Route
          path="/"
          element={
            <ProtectedRoute>
              <Dashboard />
            </ProtectedRoute>
          }
        />
        <Route
          path="/data/:id"
          element={
            <ProtectedRoute>
              <DataDetail />
            </ProtectedRoute>
          }
        />
        <Route path="*" element={<Navigate to="/" replace />} />
      </Routes>
    </BrowserRouter>
  );
}
```

Checklist routing:

- Route publik tidak membutuhkan token.
- Route private dibungkus protected route.
- Route detail memakai parameter seperti `:id`.
- Route fallback diarahkan ke halaman yang aman.

## Protected Route

Protected route hanya menjaga pengalaman pengguna di frontend. Validasi akses yang sebenarnya tetap harus dilakukan backend.

```jsx
import { Navigate } from "react-router-dom";

export default function ProtectedRoute({ children }) {
  const token = localStorage.getItem("token");

  if (!token) {
    return <Navigate to="/login" replace />;
  }

  return children;
}
```

Catatan:

- Jangan menganggap token di browser pasti valid.
- Jika API mengembalikan `401`, hapus token dan arahkan user ke login.
- Simpan informasi user seperlunya saja di browser.

## API Request Pattern

Pola yang rapi adalah membuat satu API client. Contoh dengan axios:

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

export default api;
```

Contoh `.env`:

```env
VITE_API_BASE_URL=http://localhost:8000/api
VITE_STORAGE_URL=http://localhost:8000/storage
```

Tips:

- Jangan hardcode base URL di banyak file.
- Gunakan `VITE_` untuk env frontend Vite.
- Restart dev server setelah mengubah `.env`.

## Token Storage

Pola sederhana:

```jsx
function saveSession({ token, user }) {
  localStorage.setItem("token", token);
  localStorage.setItem("user", JSON.stringify(user));
}

function clearSession() {
  localStorage.removeItem("token");
  localStorage.removeItem("user");
}

function getCurrentUser() {
  const raw = localStorage.getItem("user");
  return raw ? JSON.parse(raw) : null;
}
```

Catatan keamanan:

- `localStorage` mudah dipakai, tetapi dapat dibaca JavaScript.
- Hindari menyimpan data sensitif selain token dan data user minimum.
- Selalu sediakan alur logout yang membersihkan state frontend.

## Form Handling

Pola form login atau form data biasa:

```jsx
import { useState } from "react";
import api from "../api/client";

export default function DataForm() {
  const [form, setForm] = useState({ title: "", description: "" });
  const [loading, setLoading] = useState(false);
  const [errors, setErrors] = useState({});

  function handleChange(event) {
    const { name, value } = event.target;
    setForm((current) => ({ ...current, [name]: value }));
  }

  async function handleSubmit(event) {
    event.preventDefault();
    setLoading(true);
    setErrors({});

    try {
      await api.post("/items", form);
      setForm({ title: "", description: "" });
    } catch (error) {
      setErrors(error.response?.data?.errors || {});
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="title" value={form.title} onChange={handleChange} />
      {errors.title && <p>{errors.title[0]}</p>}

      <textarea
        name="description"
        value={form.description}
        onChange={handleChange}
      />

      <button type="submit" disabled={loading}>
        {loading ? "Menyimpan..." : "Simpan"}
      </button>
    </form>
  );
}
```

Checklist form:

- Pakai `event.preventDefault()`.
- Tambahkan loading agar submit tidak dobel.
- Tampilkan error validasi dekat input.
- Reset form hanya setelah request berhasil.
- Jangan mengirim field kosong jika backend tidak membutuhkannya.

## Preview File atau Gambar

Gunakan `URL.createObjectURL` untuk preview lokal sebelum upload.

```jsx
import { useEffect, useState } from "react";

export default function ImagePicker() {
  const [file, setFile] = useState(null);
  const [previewUrl, setPreviewUrl] = useState("");

  function handleFileChange(event) {
    const selected = event.target.files?.[0];
    setFile(selected || null);
  }

  useEffect(() => {
    if (!file) {
      setPreviewUrl("");
      return;
    }

    const objectUrl = URL.createObjectURL(file);
    setPreviewUrl(objectUrl);

    return () => URL.revokeObjectURL(objectUrl);
  }, [file]);

  return (
    <div>
      <input type="file" accept="image/*" onChange={handleFileChange} />
      {previewUrl && <img src={previewUrl} alt="Preview" />}
    </div>
  );
}
```

Tips:

- Batasi tipe file dengan `accept`.
- Validasi ukuran file di frontend untuk feedback cepat.
- Tetap lakukan validasi file di backend.
- Revoke object URL agar memory tidak menumpuk.

## Menampilkan List dan Detail Data

Pola mengambil list:

```jsx
import { useEffect, useState } from "react";
import api from "../api/client";

export default function DataList() {
  const [items, setItems] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    let active = true;

    async function loadItems() {
      try {
        const response = await api.get("/items");
        if (active) setItems(response.data.data || []);
      } catch {
        if (active) setError("Data gagal dimuat.");
      } finally {
        if (active) setLoading(false);
      }
    }

    loadItems();

    return () => {
      active = false;
    };
  }, []);

  if (loading) return <p>Memuat...</p>;
  if (error) return <p>{error}</p>;
  if (items.length === 0) return <p>Belum ada data.</p>;

  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.title}</li>
      ))}
    </ul>
  );
}
```

Pola mengambil detail:

```jsx
import { useEffect, useState } from "react";
import { useParams } from "react-router-dom";
import api from "../api/client";

export default function DataDetail() {
  const { id } = useParams();
  const [item, setItem] = useState(null);

  useEffect(() => {
    api.get(`/items/${id}`).then((response) => {
      setItem(response.data.data);
    });
  }, [id]);

  if (!item) return <p>Memuat...</p>;

  return <h1>{item.title}</h1>;
}
```

Checklist data:

- Gunakan `key` yang stabil saat render list.
- Siapkan empty state.
- Siapkan state loading dan error.
- Jangan render properti nested sebelum data tersedia.

## Loading dan Error State

Minimal state yang sering dibutuhkan:

```jsx
const [loading, setLoading] = useState(false);
const [error, setError] = useState("");
const [data, setData] = useState(null);
```

Pola tampilan:

- Loading: tampilkan teks pendek atau skeleton.
- Error: tampilkan pesan yang bisa ditindaklanjuti.
- Empty: tampilkan pesan ketika request berhasil tetapi data kosong.
- Success: tampilkan data utama.

Untuk error validasi Laravel, biasanya formatnya:

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "title": ["The title field is required."]
  }
}
```

## Responsive UI

Checklist cepat:

- Gunakan container dengan `max-width` agar konten tidak terlalu melebar.
- Pakai grid atau flex yang berubah di breakpoint kecil.
- Pastikan tombol mudah disentuh di layar mobile.
- Jangan mengandalkan hover untuk aksi penting.
- Gunakan `object-fit: cover` untuk gambar card.
- Uji layout pada lebar sekitar 360px, 768px, dan desktop.

Contoh class Tailwind generik:

```jsx
<section className="mx-auto w-full max-w-5xl px-4 py-6">
  <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
    {items.map((item) => (
      <article key={item.id} className="rounded-lg border p-4">
        <h2 className="text-base font-semibold">{item.title}</h2>
      </article>
    ))}
  </div>
</section>
```

## State Management

Mulai dari state lokal dulu:

- `useState` untuk form, modal, loading.
- `useEffect` untuk mengambil data saat halaman dibuka.
- Context untuk session user atau tema.
- Library state tambahan dipakai jika data sudah lintas banyak halaman.

Contoh auth context sederhana:

```jsx
import { createContext, useContext, useState } from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(() => {
    const raw = localStorage.getItem("user");
    return raw ? JSON.parse(raw) : null;
  });

  return (
    <AuthContext.Provider value={{ user, setUser }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  return useContext(AuthContext);
}
```

## Common Frontend Bugs dan Fixes

`Cannot read properties of null`

- Penyebab: data belum selesai dimuat.
- Fix: render loading dulu atau gunakan optional chaining.

```jsx
<p>{user?.name || "Memuat..."}</p>
```

`map is not a function`

- Penyebab: state awal bukan array atau response bukan array.
- Fix: set default `[]` dan normalisasi response.

```jsx
setItems(Array.isArray(response.data.data) ? response.data.data : []);
```

Token tidak terkirim

- Cek nama key token di `localStorage`.
- Cek interceptor axios.
- Cek header `Authorization: Bearer <token>`.

Halaman refresh kembali ke login

- Cek protected route membaca token dari tempat yang sama.
- Cek token tidak dihapus oleh interceptor karena request `401`.

Gambar tidak tampil

- Cek URL file menggunakan host backend, bukan host frontend.
- Cek file sudah tersedia di storage public backend.
- Cek path dari API tidak diawali slash ganda.

Form upload kosong di backend

- Pastikan memakai `FormData`.
- Jangan set manual `Content-Type` jika memakai axios dan `FormData`.
- Pastikan nama field file sama dengan validasi backend.

## Checklist Sebelum Commit

- Semua route penting bisa dibuka.
- Login dan logout berjalan.
- Request protected mengirim Bearer Token.
- Loading, error, dan empty state tersedia.
- Form menampilkan error validasi.
- Layout tetap rapi di mobile.
- Tidak ada URL backend hardcode di banyak file.
- Console browser bersih dari error penting.
