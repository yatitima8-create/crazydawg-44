# Integrasi Frontend dan Backend - Referensi Cepat

Dokumen ini fokus ke kode integrasi React dan Laravel: base URL, token, endpoint, JSON, multipart upload, URL file, dan error yang paling sering muncul.

## Kontrak Utama

- Backend API berjalan di `http://localhost:8000/api/v1`.
- Frontend memakai Axios instance dari `frontend/src/api.js`.
- Endpoint protected wajib memakai `Authorization: Bearer <token>`.
- Token disimpan di `localStorage` dengan key `token`.
- Data user disimpan di `localStorage` dengan key `user`.
- File upload backend disimpan ke disk `public` dan ditampilkan lewat `/storage/{file_path}`.

## Full File Integrasi: `frontend/src/api.js`

```js
import axios from 'axios'

const api = axios.create({
  baseURL: 'http://localhost:8000/api/v1',
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  }
})

api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response && error.response.status === 401) {
      localStorage.removeItem('token')
      localStorage.removeItem('user')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default api
```

## Full File Routing Frontend: `frontend/src/App.jsx`

```jsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom'
import Login from './pages/Login'
import Register from './pages/Register'
import Home from './pages/Home'
import Profile from './pages/Profile'

function PrivateRoute({ children }) {
  const token = localStorage.getItem('token')
  return token ? children : <Navigate to="/login" />
}

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/login" element={<Login />} />
        <Route path="/register" element={<Register />} />
        <Route path="/" element={<PrivateRoute><Home /></PrivateRoute>} />
        <Route path="/profile/:username" element={<PrivateRoute><Profile /></PrivateRoute>} />
        <Route path="*" element={<Navigate to="/" />} />
      </Routes>
    </BrowserRouter>
  )
}

export default App
```

## Full File Route Backend: `backend/routes/api.php`

```php
<?php

use App\Http\Controllers\Api\{AuthController, PostController, UserController, FollowController};
use Illuminate\Support\Facades\Route;

Route::prefix('v1/auth')->group(function () {
    Route::post('/register', [AuthController::class, 'register']);
    Route::post('/login', [AuthController::class, 'login']);
});

Route::middleware('auth:sanctum')->prefix('v1')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout']);

    Route::get('/users/{username}', [UserController::class, 'show']);
    Route::post('/users/profile', [UserController::class, 'updateProfile']);
    
    Route::post('/users/{username}/follow', [FollowController::class, 'follow']);
    Route::delete('/users/{username}/unfollow', [FollowController::class, 'unfollow']);
    Route::get('/following', [FollowController::class, 'following']);

    Route::get('/posts', [PostController::class, 'index']);
    Route::post('/posts', [PostController::class, 'store']);
    Route::delete('/posts/{id}', [PostController::class, 'destroy']);
});
```

## Endpoint yang Dipakai Frontend

```text
POST   /auth/register
POST   /auth/login
POST   /logout
GET    /posts
POST   /posts
DELETE /posts/{id}
GET    /users/{username}
POST   /users/profile
POST   /users/{username}/follow
DELETE /users/{username}/unfollow
GET    /following
```

Semua endpoint di atas dipanggil dengan prefix:

```text
http://localhost:8000/api/v1
```

## Login: JSON Request dan Simpan Token

Frontend:

```js
const handleSubmit = async (e) => {
  e.preventDefault()
  setLoading(true)
  setError('')

  try {
    const res = await api.post('/auth/login', form)
    localStorage.setItem('token', res.data.token)
    localStorage.setItem('user', JSON.stringify(res.data.user))
    navigate('/')
  } catch (err) {
    setError(err.response?.data?.message || 'Username atau password salah')
  } finally {
    setLoading(false)
  }
}
```

Backend:

```php
public function login(Request $request)
{
    $request->validate([
        'username' => 'required',
        'password' => 'required',
    ]);

    $user = User::where('username', $request->username)->first();

    if (!$user || !Hash::check($request->password, $user->password)) {
        return response()->json(['message' => 'Username atau password salah'], 401);
    }

    $token = $user->createToken('auth_token')->plainTextToken;

    return response()->json([
        'message' => 'Login Berhasil',
        'token' => $token,
        'user' => $user
    ]);
}
```

## Register: Catatan Kontrak

Frontend saat ini menyimpan `res.data.token` setelah register:

```js
const res = await api.post('/auth/register', form)
localStorage.setItem('token', res.data.token)
localStorage.setItem('user', JSON.stringify(res.data.user))
navigate('/')
```

Backend register saat ini belum mengirim token:

```php
return response()->json(['message' => 'Registrasi Berhasil', 'user' => $user], 201);
```

Pilihan praktis:

- Ubah backend register agar mengembalikan token juga; atau
- Setelah register berhasil, arahkan user ke `/login`.

## Logout

Frontend lokal:

```js
localStorage.removeItem('token')
localStorage.removeItem('user')
navigate('/login')
```

Frontend plus cabut token backend:

```js
try {
  await api.post('/logout')
} finally {
  localStorage.removeItem('token')
  localStorage.removeItem('user')
  navigate('/login')
}
```

Backend:

```php
public function logout(Request $request)
{
    $request->user()->currentAccessToken()->delete();
    return response()->json(['message' => 'Logout Berhasil']);
}
```

## Ambil List Data

Frontend:

```js
const fetchPosts = async () => {
  try {
    const res = await api.get('/posts')
    setPosts(res.data.data || [])
  } catch (err) {
    console.error(err)
  }
}
```

Backend:

```php
public function index(Request $request)
{
    $user = $request->user();
    
    $followingIds = $user->following()->pluck('following_id')->toArray();
    $followingIds[] = $user->id;

    $posts = Post::with(['user', 'attachments'])
        ->whereIn('user_id', $followingIds)
        ->orderBy('created_at', 'desc')
        ->get();

    return response()->json([
        'message' => 'Berhasil mengambil postingan',
        'data' => $posts
    ]);
}
```

## Create Data dengan Multipart Upload

Frontend:

```js
const handlePost = async (e) => {
  e.preventDefault()
  setLoading(true)
  setError('')

  try {
    const formData = new FormData()
    formData.append('caption', caption)
    if (image) formData.append('image', image)

    await api.post('/posts', formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    })

    setCaption('')
    setImage(null)
    setPreview(null)
    fetchPosts()
  } catch (err) {
    setError(err.response?.data?.message || 'Gagal membuat data')
  } finally {
    setLoading(false)
  }
}
```

Backend:

```php
public function store(Request $request)
{
    $request->validate([
        'caption' => 'required|string|max:1000',
        'image' => 'nullable|image|mimes:jpeg,png,jpg|max:2048',
    ]);

    $post = Post::create([
        'user_id' => $request->user()->id,
        'caption' => $request->caption,
    ]);

    if ($request->hasFile('image')) {
        $file = $request->file('image');
        $path = $file->store('posts', 'public');
        
        $post->attachments()->create([
            'file_path' => $path,
            'mime_type' => $file->getClientMimeType(),
            'file_size' => $file->getSize()
        ]);
    }

    return response()->json(['message' => 'Postingan berhasil dibuat', 'data' => $post], 201);
}
```

## Preview Gambar Sebelum Upload

```js
const handleImageChange = (e) => {
  const file = e.target.files[0]
  if (!file) return

  setImage(file)

  const reader = new FileReader()
  reader.onload = () => setPreview(reader.result)
  reader.readAsDataURL(file)
}
```

Input file:

```jsx
<input type="file" accept="image/*" onChange={handleImageChange} className="hidden" />
```

## Tampilkan File dari Storage Backend

Frontend:

```jsx
{post.attachments?.[0]?.file_path && (
  <img
    src={`http://localhost:8000/storage/${post.attachments[0].file_path}`}
    className="w-full object-cover max-h-96"
  />
)}
```

Backend filesystem public:

```php
'public' => [
    'driver' => 'local',
    'root' => storage_path('app/public'),
    'url' => rtrim(env('APP_URL', 'http://localhost'), '/').'/storage',
    'visibility' => 'public',
    'throw' => false,
    'report' => false,
],
```

Wajib jalankan:

```bash
php artisan storage:link
```

## Detail Data Berdasarkan Username

Frontend:

```js
const { username } = useParams()

useEffect(() => {
  fetchProfile()
}, [username])

const fetchProfile = async () => {
  setLoading(true)
  setError('')

  try {
    const res = await api.get(`/users/${username.trim()}`)
    const userData = res.data.data || res.data
    setProfile(userData)
    setPosts(userData.posts || [])
    setIsFollowing(userData.is_following || false)
  } catch (err) {
    setError(`Gagal memuat profil @${username}.`)
  } finally {
    setLoading(false)
  }
}
```

Backend:

```php
public function show(Request $request, $username)
{
    $username = trim($username);
    $user = User::whereRaw('LOWER(username) = ?', [strtolower($username)])->firstOrFail();
    $currentUser = $request->user();
    
    $isFollowing = $currentUser->isFollowing($user->id);
    $isOwn = $currentUser->id === $user->id;

    $canView = !$user->is_private || $isFollowing || $isOwn;

    $posts = $canView 
        ? $user->posts()->with(['attachments'])->orderBy('created_at', 'desc')->get()
        : collect([]);

    $user->posts = $posts;
    $user->is_following = $isFollowing;
    $user->followers_count = $user->followers()->count();
    $user->following_count = $user->following()->count();
    $user->following_list = $user->following()->limit(5)->get();

    return response()->json(['data' => $user]);
}
```

## Update Profil dengan FormData

Frontend:

```js
const handleSaveEdit = async (e) => {
  e.preventDefault()
  setEditLoading(true)

  try {
    const formData = new FormData()
    formData.append('name', editForm.name)
    formData.append('bio', editForm.bio || '')
    formData.append('is_private', editForm.is_private ? 1 : 0)

    const res = await api.post('/users/profile', formData)

    setProfile(prev => ({
      ...prev,
      name: res.data.data.name,
      bio: res.data.data.bio,
      is_private: res.data.data.is_private
    }))

    localStorage.setItem('user', JSON.stringify({
      ...currentUser,
      name: res.data.data.name
    }))
  } catch (err) {
    setEditMsg('Gagal')
  } finally {
    setEditLoading(false)
  }
}
```

Backend:

```php
public function updateProfile(Request $request)
{
    $user = $request->user();
    
    $validated = $request->validate([
        'username' => 'sometimes|string|max:30|unique:users,username,' . $user->id,
        'name' => 'sometimes|string|max:100',
        'bio' => 'sometimes|nullable|string|max:500',
        'is_private' => 'sometimes|boolean',
        'profile_pict' => 'sometimes|image|mimes:jpeg,png,jpg|max:2048'
    ]);

    if ($request->hasFile('profile_pict')) {
        if ($user->profile_pict) Storage::disk('public')->delete($user->profile_pict);
        $path = $request->file('profile_pict')->store('profiles', 'public');
        $validated['profile_pict'] = $path;
    }

    $user->update($validated);

    return response()->json(['message' => 'Profil diperbarui', 'data' => $user]);
}
```

## Delete Data dan Sync State

Frontend:

```js
const handleDelete = async (id) => {
  if (!confirm('Hapus data ini?')) return

  try {
    await api.delete(`/posts/${id}`)
    setPosts(posts.filter(p => p.id !== id))
  } catch (err) {
    alert('Gagal menghapus data')
  }
}
```

Backend:

```php
public function destroy(Request $request, $id)
{
    $post = Post::findOrFail($id);
    
    if ($post->user_id !== $request->user()->id) {
        return response()->json(['message' => 'Unauthorized'], 403);
    }

    foreach ($post->attachments as $attachment) {
        Storage::disk('public')->delete($attachment->file_path);
    }

    $post->delete();

    return response()->json(['message' => 'Postingan berhasil dihapus']);
}
```

## Follow dan Unfollow

Frontend:

```js
const handleFollow = async () => {
  try {
    await api.post(`/users/${username}/follow`)
    setIsFollowing(true)
    setProfile(prev => ({ ...prev, followers_count: prev.followers_count + 1 }))
  } catch (err) {
    alert('Gagal follow')
  }
}

const handleUnfollow = async () => {
  try {
    await api.delete(`/users/${username}/unfollow`)
    setIsFollowing(false)
    setProfile(prev => ({ ...prev, followers_count: prev.followers_count - 1 }))
  } catch (err) {
    alert('Gagal unfollow')
  }
}
```

Backend:

```php
public function follow(Request $request, $username)
{
    $userToFollow = User::where('username', $username)->firstOrFail();
    $user = $request->user();

    if ($user->id === $userToFollow->id) {
        return response()->json(['message' => 'Tidak bisa mengikuti diri sendiri'], 400);
    }

    $user->following()->syncWithoutDetaching([$userToFollow->id]);

    return response()->json(['message' => 'Berhasil mengikuti @' . $username]);
}

public function unfollow(Request $request, $username)
{
    $userToUnfollow = User::where('username', $username)->firstOrFail();
    $request->user()->following()->detach($userToUnfollow->id);

    return response()->json(['message' => 'Berhenti mengikuti @' . $username]);
}
```

## Error dan Fix Cepat

`401 Unauthorized`

```text
Cek: localStorage.token
Cek: Authorization: Bearer <token>
Cek: endpoint berada di middleware auth:sanctum
Fix: login ulang atau pastikan interceptor api.js dipakai
```

`403 Forbidden`

```text
Cek: user login adalah pemilik data
Cek: kondisi $post->user_id !== $request->user()->id
Fix: tampilkan tombol edit/hapus hanya untuk pemilik data
```

`404 Not Found`

```text
Cek: baseURL sudah /api/v1
Cek: username atau ID benar
Cek: route ada di php artisan route:list
Fix: samakan URL frontend dengan routes/api.php
```

`422 Validation Error`

```text
Cek: field caption wajib untuk create post
Cek: field image untuk upload konten
Cek: field profile_pict untuk foto profil
Cek: ukuran max 2048 KB dan mime jpeg/png/jpg
Fix: samakan nama field frontend dengan validasi backend
```

`500 Server Error`

```text
Cek: backend/storage/logs
Cek: migration sudah jalan
Cek: $fillable model
Cek: storage link
Fix: jalankan php artisan storage:link dan sesuaikan fillable jika perlu
```

`CORS atau Network Error`

```text
Cek: backend berjalan di localhost:8000
Cek: frontend memanggil http://localhost:8000/api/v1
Cek: terminal backend menerima request
Fix: update baseURL atau konfigurasi CORS Laravel sesuai kebutuhan
```

## Checklist Sebelum Running

Backend:

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan storage:link
php artisan serve
```

Frontend:

```bash
npm install
npm run dev
```

Cek manual:

- Login berhasil dan `localStorage.token` terisi.
- Request protected punya header Bearer Token.
- List data dari `/posts` tampil.
- Create data tanpa file berhasil.
- Create data dengan file berhasil.
- File tampil dari `/storage/...`.
- Detail pengguna tampil dari `/users/{username}`.
- Update profil mengubah state dan `localStorage.user`.
- Delete data menghapus item dari state.
- Token invalid diarahkan kembali ke login.
