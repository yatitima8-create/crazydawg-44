# Frontend - Catatan Cepat dan Referensi Kode

Dokumen ini dipakai sebagai referensi cepat saat mengubah frontend React di folder `frontend`. Bagian teori sengaja dipangkas; fokus utama ada pada alur dan kode file inti.

Catatan: teks UI yang berisi identitas aplikasi dinetralkan di dokumentasi ini. Struktur, endpoint, state, dan pola request tetap mengikuti project.

## Alur Singkat

- Entry point: `src/main.jsx` render `src/App.jsx`.
- Routing: `src/App.jsx` memakai `BrowserRouter`, `Routes`, dan `PrivateRoute`.
- Token: disimpan di `localStorage` dengan key `token`.
- Data user aktif: disimpan di `localStorage` dengan key `user`.
- API: semua request lewat `src/api.js`.
- Upload gambar: pakai `FormData`, field file untuk konten adalah `image`.
- File upload ditampilkan dari `http://localhost:8000/storage/{file_path}`.

## Struktur File Utama

```text
frontend/src/
├── api.js
├── main.jsx
├── App.jsx
├── index.css
├── components/
│   └── Navbar.jsx
└── pages/
    ├── Login.jsx
    ├── Register.jsx
    ├── Home.jsx
    └── Profile.jsx
```

## `src/api.js`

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

## `src/main.jsx`

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

## `src/App.jsx`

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

## `src/components/Navbar.jsx`

```jsx
import { useState } from 'react'
import { Link, useNavigate } from 'react-router-dom'

function Navbar({ dark, setDark }) {
  const navigate = useNavigate()
  const user = JSON.parse(localStorage.getItem('user') || '{}')
  const [search, setSearch] = useState('')

  const handleSearch = (e) => {
    e.preventDefault()
    if (search.trim()) {
      navigate(`/profile/${search.trim()}`)
      setSearch('')
    }
  }

  const handleLogout = () => {
    localStorage.removeItem('token')
    localStorage.removeItem('user')
    navigate('/login')
  }

  const toggleDark = () => {
    const next = !dark
    setDark(next)
    localStorage.setItem('dark', String(next))
    if (next) {
      document.documentElement.classList.add('dark')
    } else {
      document.documentElement.classList.remove('dark')
    }
  }

  return (
    <nav className="sticky top-0 z-20 bg-white dark:bg-gray-900 border-b border-gray-200 dark:border-gray-800 px-4 py-3 shadow-sm">
      <div className="max-w-2xl mx-auto flex items-center justify-between gap-4">
        <div className="flex items-center gap-4 flex-1">
          <Link to="/" className="text-xl font-bold text-blue-600 dark:text-blue-400 tracking-tight shrink-0">
            Aplikasi
          </Link>
          <form onSubmit={handleSearch} className="relative hidden sm:block flex-1 max-w-[200px]">
            <input
              type="text"
              placeholder="Cari username..."
              value={search}
              onChange={(e) => setSearch(e.target.value)}
              className="w-full bg-gray-100 dark:bg-gray-800 border-none rounded-full px-4 py-1.5 text-xs outline-none focus:ring-2 focus:ring-blue-500 transition"
            />
          </form>
          <Link to="/" className="text-sm text-gray-500 dark:text-gray-400 hover:text-blue-600 dark:hover:text-blue-400 transition font-medium">
            Home
          </Link>
        </div>

        <div className="flex items-center gap-2">
          <button onClick={toggleDark} className="w-9 h-9 flex items-center justify-center rounded-full bg-gray-100 dark:bg-gray-800 hover:bg-gray-200 dark:hover:bg-gray-700 transition text-xs">
            {dark ? 'Light' : 'Dark'}
          </button>
          <Link to={`/profile/${user.username}`} className="flex items-center gap-2 hover:opacity-80 transition">
            <div className="w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white text-xs font-bold">
              {user.name?.[0]?.toUpperCase()}
            </div>
            <span className="text-sm text-gray-700 dark:text-gray-300 hidden sm:block">@{user.username}</span>
          </Link>
          <button onClick={handleLogout} className="text-sm bg-red-500 hover:bg-red-600 text-white px-3 py-1.5 rounded-lg transition">
            Logout
          </button>
        </div>
      </div>
    </nav>
  )
}

export default Navbar
```

## `src/pages/Login.jsx`

```jsx
import { useState, useEffect } from 'react'
import { useNavigate, Link } from 'react-router-dom'
import api from '../api'

function Login() {
  const [form, setForm] = useState({ username: '', password: '' })
  const [error, setError] = useState('')
  const [loading, setLoading] = useState(false)
  const [dark, setDark] = useState(() => localStorage.getItem('dark') !== null ? localStorage.getItem('dark') === 'true' : true)
  const navigate = useNavigate()

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark)
  }, [dark])

  const toggleDark = () => {
    const next = !dark
    setDark(next)
    localStorage.setItem('dark', String(next))
  }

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

  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-950 flex items-center justify-center px-4">
      <button onClick={toggleDark} className="fixed top-4 right-4 w-9 h-9 flex items-center justify-center rounded-full bg-gray-200 dark:bg-gray-800 hover:opacity-80 transition text-xs">
        {dark ? 'Light' : 'Dark'}
      </button>
      <div className="w-full max-w-sm">
        <div className="text-center mb-8">
          <div className="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center text-white text-2xl font-bold mx-auto mb-4">AP</div>
          <h1 className="text-3xl font-bold text-gray-900 dark:text-white">Masuk</h1>
          <p className="text-gray-500 dark:text-gray-400 text-sm mt-1">Masuk ke akunmu</p>
        </div>
        <div className="bg-white dark:bg-gray-900 rounded-2xl p-7 shadow-sm border border-gray-200 dark:border-gray-800">
          {error && <div className="bg-red-50 dark:bg-red-500/20 border border-red-300 dark:border-red-500 text-red-600 dark:text-red-400 rounded-xl p-3 mb-4 text-sm">{error}</div>}
          <form onSubmit={handleSubmit} className="space-y-4">
            <div>
              <label className="text-gray-600 dark:text-gray-400 text-sm block mb-1.5 font-medium">Username</label>
              <input type="text" placeholder="Username" value={form.username} onChange={(e) => setForm({ ...form, username: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200 dark:border-gray-700 text-sm" required />
            </div>
            <div>
              <label className="text-gray-600 dark:text-gray-400 text-sm block mb-1.5 font-medium">Password</label>
              <input type="password" placeholder="Password" value={form.password} onChange={(e) => setForm({ ...form, password: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200 dark:border-gray-700 text-sm" required />
            </div>
            <button type="submit" disabled={loading} className="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-xl py-3 transition disabled:opacity-50 text-sm">{loading ? 'Masuk...' : 'Masuk'}</button>
          </form>
          <p className="text-center text-gray-500 dark:text-gray-400 text-sm mt-5">Belum punya akun? <Link to="/register" className="text-blue-500 hover:text-blue-600 font-medium">Daftar</Link></p>
        </div>
      </div>
    </div>
  )
}

export default Login
```

## `src/pages/Register.jsx`

```jsx
import { useState, useEffect } from 'react'
import { useNavigate, Link } from 'react-router-dom'
import api from '../api'

function Register() {
  const [form, setForm] = useState({ username: '', name: '', password: '' })
  const [error, setError] = useState('')
  const [loading, setLoading] = useState(false)
  const [dark, setDark] = useState(() => localStorage.getItem('dark') !== null ? localStorage.getItem('dark') === 'true' : true)
  const navigate = useNavigate()

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark)
  }, [dark])

  const toggleDark = () => {
    const next = !dark
    setDark(next)
    localStorage.setItem('dark', String(next))
  }

  const handleSubmit = async (e) => {
    e.preventDefault()
    setLoading(true)
    setError('')
    try {
      const res = await api.post('/auth/register', form)
      localStorage.setItem('token', res.data.token)
      localStorage.setItem('user', JSON.stringify(res.data.user))
      navigate('/')
    } catch (err) {
      setError(err.response?.data?.message || 'Registrasi gagal.')
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-950 flex items-center justify-center px-4">
      <button onClick={toggleDark} className="fixed top-4 right-4 w-9 h-9 flex items-center justify-center rounded-full bg-gray-200 dark:bg-gray-800 hover:opacity-80 transition text-xs">
        {dark ? 'Light' : 'Dark'}
      </button>
      <div className="w-full max-w-sm">
        <div className="text-center mb-8">
          <div className="w-16 h-16 bg-blue-600 rounded-2xl flex items-center justify-center text-white text-2xl font-bold mx-auto mb-4">AP</div>
          <h1 className="text-3xl font-bold text-gray-900 dark:text-white">Daftar</h1>
          <p className="text-gray-500 dark:text-gray-400 text-sm mt-1">Buat akun baru</p>
        </div>
        <div className="bg-white dark:bg-gray-900 rounded-2xl p-7 shadow-sm border border-gray-200 dark:border-gray-800">
          {error && <div className="bg-red-50 dark:bg-red-500/20 border border-red-300 dark:border-red-500 text-red-600 dark:text-red-400 rounded-xl p-3 mb-4 text-sm">{error}</div>}
          <form onSubmit={handleSubmit} className="space-y-4">
            <div>
              <label className="text-gray-600 dark:text-gray-400 text-sm block mb-1.5 font-medium">Username</label>
              <input type="text" placeholder="Username unik" value={form.username} onChange={(e) => setForm({ ...form, username: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200 dark:border-gray-700 text-sm" required />
            </div>
            <div>
              <label className="text-gray-600 dark:text-gray-400 text-sm block mb-1.5 font-medium">Nama Lengkap</label>
              <input type="text" placeholder="Nama pengguna" value={form.name} onChange={(e) => setForm({ ...form, name: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200 dark:border-gray-700 text-sm" required />
            </div>
            <div>
              <label className="text-gray-600 dark:text-gray-400 text-sm block mb-1.5 font-medium">Password</label>
              <input type="password" placeholder="Minimal 6 karakter" value={form.password} onChange={(e) => setForm({ ...form, password: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 border border-gray-200 dark:border-gray-700 text-sm" required />
            </div>
            <button type="submit" disabled={loading} className="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-xl py-3 transition disabled:opacity-50 text-sm">{loading ? 'Mendaftar...' : 'Daftar Sekarang'}</button>
          </form>
          <p className="text-center text-gray-500 dark:text-gray-400 text-sm mt-5">Sudah punya akun? <Link to="/login" className="text-blue-500 hover:text-blue-600 font-medium">Login</Link></p>
        </div>
      </div>
    </div>
  )
}

export default Register
```

## `src/pages/Home.jsx`

```jsx
import { useState, useEffect } from 'react'
import { Link } from 'react-router-dom'
import api from '../api'
import Navbar from '../components/Navbar'

function Home() {
  const [posts, setPosts] = useState([])
  const [caption, setCaption] = useState('')
  const [image, setImage] = useState(null)
  const [preview, setPreview] = useState(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState('')
  const [dark, setDark] = useState(() => localStorage.getItem('dark') !== null ? localStorage.getItem('dark') === 'true' : true)
  const user = JSON.parse(localStorage.getItem('user') || '{}')

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark)
  }, [dark])

  useEffect(() => {
    fetchPosts()
  }, [])

  const fetchPosts = async () => {
    try {
      const res = await api.get('/posts')
      setPosts(res.data.data || [])
    } catch (err) {
      console.error(err)
    }
  }

  const handleImageChange = (e) => {
    const file = e.target.files[0]
    if (!file) return
    setImage(file)
    const reader = new FileReader()
    reader.onload = () => setPreview(reader.result)
    reader.readAsDataURL(file)
  }

  const handlePost = async (e) => {
    e.preventDefault()
    setLoading(true)
    setError('')
    try {
      const formData = new FormData()
      formData.append('caption', caption)
      if (image) formData.append('image', image)
      await api.post('/posts', formData, { headers: { 'Content-Type': 'multipart/form-data' } })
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

  const handleDelete = async (id) => {
    if (!confirm('Hapus data ini?')) return
    try {
      await api.delete(`/posts/${id}`)
      setPosts(posts.filter(p => p.id !== id))
    } catch (err) {
      alert('Gagal menghapus data')
    }
  }

  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-950 text-gray-900 dark:text-white">
      <Navbar dark={dark} setDark={setDark} />
      <div className="max-w-xl mx-auto px-4 py-6 space-y-5">
        <div className="bg-white dark:bg-gray-900 rounded-2xl shadow-sm border border-gray-200 dark:border-gray-800 p-5">
          <div className="flex items-center gap-3 mb-4">
            <div className="w-10 h-10 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold">{user.name?.[0]?.toUpperCase()}</div>
            <span className="text-gray-500 dark:text-gray-400 text-sm">Tulis konten baru</span>
          </div>
          {error && <div className="bg-red-50 dark:bg-red-500/20 border border-red-300 dark:border-red-500 text-red-600 dark:text-red-400 rounded-xl p-3 mb-3 text-sm">{error}</div>}
          <form onSubmit={handlePost}>
            <textarea placeholder="Tulis sesuatu..." value={caption} onChange={(e) => setCaption(e.target.value)} rows={3} className="w-full bg-gray-50 dark:bg-gray-800 text-gray-900 dark:text-white rounded-xl px-4 py-3 outline-none focus:ring-2 focus:ring-blue-500 resize-none text-sm border border-gray-200 dark:border-gray-700" required />
            {preview && <div className="relative mt-3 rounded-xl overflow-hidden">
              <img src={preview} alt="Preview" className="w-full max-h-60 object-cover" />
              <button type="button" onClick={() => { setImage(null); setPreview(null); }} className="absolute top-2 right-2 bg-black/60 hover:bg-black/80 text-white rounded-full w-7 h-7 flex items-center justify-center text-sm">x</button>
            </div>}
            <div className="flex items-center justify-between mt-3">
              <label className="flex items-center gap-2 text-blue-500 hover:text-blue-600 cursor-pointer text-sm font-medium">
                <span>{image ? image.name : 'Tambah Foto'}</span>
                <input type="file" accept="image/*" onChange={handleImageChange} className="hidden" />
              </label>
              <button type="submit" disabled={loading} className="bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold px-5 py-2 rounded-full transition disabled:opacity-50">{loading ? 'Menyimpan...' : 'Posting'}</button>
            </div>
          </form>
        </div>

        {posts.length === 0 ? (
          <div className="text-center py-16 text-gray-400"><p className="text-sm">Belum ada data.</p></div>
        ) : (
          posts.map((post) => (
            <div key={post.id} className="bg-white dark:bg-gray-900 rounded-2xl shadow-sm border border-gray-200 dark:border-gray-800 overflow-hidden">
              <div className="flex items-center justify-between px-4 py-3">
                <Link to={`/profile/${post.user?.username}`} className="flex items-center gap-3 hover:opacity-80">
                  <div className="w-9 h-9 bg-blue-600 rounded-full flex items-center justify-center text-white text-sm font-bold">{post.user?.name?.[0]?.toUpperCase()}</div>
                  <div><p className="text-sm font-semibold">{post.user?.name}</p><p className="text-xs text-gray-400">@{post.user?.username}</p></div>
                </Link>
                {post.user?.id === user.id && <button onClick={() => handleDelete(post.id)} className="text-xs text-red-400 hover:text-red-500 px-2 py-1">Hapus</button>}
              </div>
              {post.attachments?.[0]?.file_path && <img src={`http://localhost:8000/storage/${post.attachments[0].file_path}`} className="w-full object-cover max-h-96" />}
              <div className="px-4 py-3"><p className="text-sm">{post.caption}</p><p className="text-xs text-gray-400 mt-1">{new Date(post.created_at).toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' })}</p></div>
            </div>
          ))
        )}
      </div>
    </div>
  )
}

export default Home
```

## `src/pages/Profile.jsx`

File ini adalah referensi utama untuk detail data, modal edit, update profil, follow/unfollow, dan proteksi konten privat.

```jsx
import { useState, useEffect } from 'react'
import { useParams, useNavigate } from 'react-router-dom'
import api from '../api'
import Navbar from '../components/Navbar'

function Profile() {
  const { username } = useParams()
  const navigate = useNavigate()
  const [profile, setProfile] = useState(null)
  const [posts, setPosts] = useState([])
  const [isFollowing, setIsFollowing] = useState(false)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState('')
  const [showEdit, setShowEdit] = useState(false)
  const [editForm, setEditForm] = useState({ name: '', bio: '', is_private: false })
  const [editLoading, setEditLoading] = useState(false)
  const [editMsg, setEditMsg] = useState('')
  const [dark, setDark] = useState(() => localStorage.getItem('dark') !== null ? localStorage.getItem('dark') === 'true' : true)
  const currentUser = JSON.parse(localStorage.getItem('user') || '{}')
  const isOwnProfile = currentUser.username?.toLowerCase() === username?.toLowerCase()

  useEffect(() => {
    document.documentElement.classList.toggle('dark', dark)
  }, [dark])

  useEffect(() => {
    fetchProfile()
  }, [username])

  const fetchProfile = async () => {
    setLoading(true)
    setError('')
    try {
      const res = await api.get(`/users/${username.trim()}`)
      const userData = res.data.data || res.data
      if (!userData || (!userData.username && !userData.id)) {
        setError(`Profil @${username} tidak ditemukan.`)
        return
      }
      setProfile(userData)
      setPosts(userData.posts || [])
      setIsFollowing(userData.is_following || false)
      setEditForm({ name: userData.name || '', bio: userData.bio || '', is_private: !!userData.is_private })
    } catch (err) {
      setError(`Gagal memuat profil @${username}.`)
    } finally {
      setLoading(false)
    }
  }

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

  const handleSaveEdit = async (e) => {
    e.preventDefault()
    setEditLoading(true)
    try {
      const formData = new FormData()
      formData.append('name', editForm.name)
      formData.append('bio', editForm.bio || '')
      formData.append('is_private', editForm.is_private ? 1 : 0)
      const res = await api.post('/users/profile', formData)
      setProfile(prev => ({ ...prev, name: res.data.data.name, bio: res.data.data.bio, is_private: res.data.data.is_private }))
      localStorage.setItem('user', JSON.stringify({ ...currentUser, name: res.data.data.name }))
      setEditMsg('Berhasil')
      setTimeout(() => setShowEdit(false), 1000)
    } catch (err) {
      setEditMsg('Gagal')
    } finally {
      setEditLoading(false)
    }
  }

  const handleDeletePost = async (id) => {
    if (!confirm('Hapus?')) return
    try {
      await api.delete(`/posts/${id}`)
      setPosts(posts.filter(p => p.id !== id))
    } catch (err) {
      alert('Gagal')
    }
  }

  if (loading) return <div className="min-h-screen bg-gray-50 dark:bg-gray-950 flex items-center justify-center text-gray-400">Memuat profil...</div>
  if (error || !profile) return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-950 text-gray-900 dark:text-white">
      <Navbar dark={dark} setDark={setDark} />
      <div className="flex flex-col items-center justify-center h-[60vh] text-center px-6">
        <h2 className="text-xl font-bold">Profil Tidak Ditemukan</h2>
        <p className="text-gray-500 mb-6">{error || 'Akun tidak tersedia.'}</p>
        <button onClick={() => navigate('/')} className="bg-blue-600 text-white px-6 py-2 rounded-full">Kembali</button>
      </div>
    </div>
  )

  const canSeePosts = isOwnProfile || !profile.is_private || isFollowing

  return (
    <div className="min-h-screen bg-gray-50 dark:bg-gray-950 text-gray-900 dark:text-white">
      <Navbar dark={dark} setDark={setDark} />
      {showEdit && (
        <div className="fixed inset-0 bg-black/50 z-30 flex items-center justify-center p-4">
          <div className="bg-white dark:bg-gray-900 rounded-2xl p-6 w-full max-w-sm">
            <h3 className="font-bold mb-4">Edit Profil</h3>
            {editMsg && <p className="text-sm mb-3 text-green-500">{editMsg}</p>}
            <form onSubmit={handleSaveEdit} className="space-y-4">
              <input type="text" value={editForm.name} onChange={e => setEditForm({ ...editForm, name: e.target.value })} className="w-full bg-gray-50 dark:bg-gray-800 rounded-xl px-4 py-2 text-sm" required />
              <textarea value={editForm.bio} onChange={e => setEditForm({ ...editForm, bio: e.target.value })} placeholder="Bio" className="w-full bg-gray-50 dark:bg-gray-800 rounded-xl px-4 py-2 text-sm" rows={3} />
              <div className="flex items-center justify-between bg-gray-50 dark:bg-gray-800 rounded-xl px-4 py-3 border border-gray-200 dark:border-gray-700">
                <span className="text-sm">Akun Privat</span>
                <input type="checkbox" checked={editForm.is_private} onChange={e => setEditForm({ ...editForm, is_private: e.target.checked })} />
              </div>
              <div className="flex gap-2 pt-2">
                <button type="button" onClick={() => setShowEdit(false)} className="flex-1 bg-gray-100 dark:bg-gray-800 py-2 rounded-xl text-sm">Batal</button>
                <button type="submit" disabled={editLoading} className="flex-1 bg-blue-600 text-white py-2 rounded-xl text-sm">{editLoading ? 'Simpan...' : 'Simpan'}</button>
              </div>
            </form>
          </div>
        </div>
      )}
      <div className="max-w-2xl mx-auto px-4 py-6">
        <div className="bg-white dark:bg-gray-900 rounded-2xl shadow-sm border border-gray-200 dark:border-gray-800 p-6 mb-6">
          <div className="flex items-start gap-5">
            <div className="w-20 h-20 bg-blue-600 rounded-full flex items-center justify-center text-3xl text-white font-bold shrink-0">{profile.name?.[0]?.toUpperCase()}</div>
            <div className="flex-1 min-w-0">
              <div className="flex items-center gap-2 flex-wrap">
                <h1 className="text-xl font-bold">{profile.name}</h1>
                {profile.is_private && <span className="text-xs bg-yellow-100 text-yellow-700 px-2 py-0.5 rounded-full">Privat</span>}
              </div>
              <p className="text-gray-500 text-sm mt-0.5">@{username}</p>
              {profile.bio && <p className="mt-2 text-sm text-gray-700 dark:text-gray-300 italic">"{profile.bio}"</p>}
              <div className="mt-3 flex gap-2">
                {isOwnProfile ? <button onClick={() => setShowEdit(true)} className="px-4 py-1.5 rounded-full text-sm bg-gray-100 dark:bg-gray-800 border border-gray-300">Edit Profil</button>
                : <button onClick={isFollowing ? handleUnfollow : handleFollow} className={`px-5 py-1.5 rounded-full text-sm font-semibold ${isFollowing ? 'bg-gray-100' : 'bg-blue-600 text-white'}`}>{isFollowing ? 'Mengikuti' : 'Follow'}</button>}
              </div>
            </div>
          </div>
          <hr className="my-5 border-gray-100 dark:border-gray-800" />
          <div className="grid grid-cols-3 text-center divide-x divide-gray-100 dark:divide-gray-800">
            <div><p className="text-2xl font-bold text-blue-600">{canSeePosts ? posts.length : '-'}</p><p className="text-xs text-gray-500 mt-0.5">Postingan</p></div>
            <div><p className="text-2xl font-bold text-blue-600">{profile.followers_count ?? 0}</p><p className="text-xs text-gray-500 mt-0.5">Followers</p></div>
            <div><p className="text-2xl font-bold text-blue-600">{profile.following_count ?? 0}</p><p className="text-xs text-gray-500 mt-0.5">Following</p></div>
          </div>
        </div>
        {profile.following_list?.length > 0 && (
          <div className="mb-6">
            <h2 className="text-sm font-semibold text-gray-400 uppercase mb-3">Mengikuti</h2>
            <div className="flex flex-wrap gap-2">
              {profile.following_list.map(f => (
                <button key={f.id} onClick={() => navigate(`/profile/${f.username}`)} className="bg-white dark:bg-gray-900 border border-gray-200 rounded-full px-4 py-1.5 flex items-center gap-2 text-xs">
                  <div className="w-5 h-5 bg-blue-100 rounded-full flex items-center justify-center text-[8px] font-bold">{f.name?.[0]?.toUpperCase()}</div>
                  <span>@{f.username}</span>
                </button>
              ))}
            </div>
          </div>
        )}
        <h2 className="text-sm font-semibold text-gray-400 uppercase mb-3">Postingan</h2>
        {!canSeePosts ? (
          <div className="bg-white dark:bg-gray-900 rounded-2xl border p-12 text-center text-gray-400">Akun Privat. Follow untuk melihat.</div>
        ) : (
          <div className="space-y-4">
            {posts.map(post => (
              <div key={post.id} className="bg-white dark:bg-gray-900 rounded-2xl border border-gray-200 dark:border-gray-800 overflow-hidden">
                {isOwnProfile && <div className="flex justify-end px-4 py-2 border-b"><button onClick={() => handleDeletePost(post.id)} className="text-xs text-red-500">Hapus</button></div>}
                {post.attachments?.[0]?.file_path && <img src={`http://localhost:8000/storage/${post.attachments[0].file_path}`} className="w-full object-cover max-h-80" />}
                <div className="px-4 py-3"><p className="text-sm">{post.caption}</p><p className="text-xs text-gray-400 mt-1">{new Date(post.created_at).toLocaleDateString()}</p></div>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  )
}

export default Profile
```

## `src/index.css`

```css
@import "tailwindcss";

@custom-variant dark (&:where(.dark, .dark *));

* {
    transition: background-color 0.2s, border-color 0.2s;
}
```

## Debug Cepat

- `401`: token hilang atau tidak terkirim. Cek `localStorage.token` dan request header.
- Register langsung masuk tapi token kosong: backend register belum mengirim `token`.
- Upload gagal: cek field `image`, mime type, ukuran file, dan header multipart.
- Gambar tidak tampil: cek URL `/storage/...` dan `php artisan storage:link`.
- List tidak update: panggil `fetchPosts()` setelah create atau filter state setelah delete.
- Profil tidak reload: pastikan `useEffect` bergantung ke `[username]`.
