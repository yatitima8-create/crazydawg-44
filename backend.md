# Catatan Backend Laravel REST API

Dokumen ini berisi catatan praktis untuk membangun backend Laravel sebagai REST API. Fokusnya pada struktur project, routing API, controller, model, migration, autentikasi token, validasi, CRUD, upload file, relasi database, dan debugging.

## Struktur Project

Folder yang paling sering disentuh:

```txt
app/
  Http/
    Controllers/
      Api/
    Middleware/
    Requests/
  Models/
database/
  migrations/
  seeders/
routes/
  api.php
config/
  cors.php
  filesystems.php
```

Catatan:

- `routes/api.php` untuk endpoint API.
- `Controller` menangani request dan response.
- `FormRequest` cocok untuk validasi yang mulai panjang.
- `Model` berisi relasi dan konfigurasi Eloquent.
- `Migration` mendefinisikan struktur tabel.
- `Seeder` membantu membuat data awal untuk development.

## API Routes

Contoh route publik dan protected:

```php
use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\ItemController;
use Illuminate\Support\Facades\Route;

Route::prefix('auth')->group(function () {
    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/register', [AuthController::class, 'register']);
});

Route::middleware('auth:sanctum')->group(function () {
    Route::post('/auth/logout', [AuthController::class, 'logout']);

    Route::apiResource('items', ItemController::class);
});
```

Tips:

- Gunakan nama endpoint yang konsisten dan mudah ditebak.
- Pakai `Route::apiResource()` untuk CRUD standar.
- Pisahkan endpoint publik dan endpoint yang butuh login.
- Pastikan semua endpoint API mengembalikan JSON.

## Controller Responsibilities

Controller sebaiknya fokus pada:

- Mengambil input request.
- Menjalankan validasi atau memakai `FormRequest`.
- Memanggil model, service, atau query.
- Mengembalikan response JSON.

Hindari controller yang terlalu penuh. Jika logic mulai panjang, pindahkan ke service class atau action class.

Contoh controller CRUD sederhana:

```php
namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Item;
use Illuminate\Http\Request;

class ItemController extends Controller
{
    public function index()
    {
        $items = Item::latest()->paginate(10);

        return response()->json([
            'data' => $items,
        ]);
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => ['required', 'string', 'max:120'],
            'description' => ['nullable', 'string'],
        ]);

        $item = Item::create($validated);

        return response()->json([
            'message' => 'Data berhasil dibuat.',
            'data' => $item,
        ], 201);
    }

    public function show(Item $item)
    {
        return response()->json([
            'data' => $item,
        ]);
    }

    public function update(Request $request, Item $item)
    {
        $validated = $request->validate([
            'title' => ['sometimes', 'required', 'string', 'max:120'],
            'description' => ['nullable', 'string'],
        ]);

        $item->update($validated);

        return response()->json([
            'message' => 'Data berhasil diperbarui.',
            'data' => $item,
        ]);
    }

    public function destroy(Item $item)
    {
        $item->delete();

        return response()->json([
            'message' => 'Data berhasil dihapus.',
        ]);
    }
}
```

## Model dan Migration

Migration menentukan struktur tabel:

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('items', function (Blueprint $table) {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('title');
            $table->text('description')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('items');
    }
};
```

Model mengatur mass assignment dan relasi:

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Item extends Model
{
    protected $fillable = [
        'user_id',
        'title',
        'description',
    ];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

Tips:

- Tambahkan field yang boleh diisi ke `$fillable`.
- Gunakan foreign key dan constraint di migration.
- Pakai `cascadeOnDelete()` jika data turunan harus ikut terhapus.
- Jalankan `php artisan migrate:fresh --seed` hanya saat aman menghapus data lokal.

## Request Validation

Validasi langsung di controller cocok untuk kasus kecil:

```php
$validated = $request->validate([
    'name' => ['required', 'string', 'max:100'],
    'email' => ['required', 'email'],
]);
```

Untuk validasi yang sering dipakai, buat Form Request:

```bash
php artisan make:request StoreItemRequest
```

Contoh isi request:

```php
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:120'],
        'image' => ['nullable', 'image', 'max:2048'],
    ];
}
```

Tips:

- Gunakan `required` untuk field wajib.
- Gunakan `nullable` untuk field opsional.
- Gunakan `sometimes` untuk update parsial.
- Validasi file tetap wajib di backend walaupun frontend sudah membatasi tipe file.

## Token-Based Authentication

Laravel Sanctum umum dipakai untuk Bearer Token API.

Checklist setup:

```bash
composer require laravel/sanctum
php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
php artisan migrate
```

Model `User` perlu memakai trait:

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens;
}
```

Contoh login:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use App\Models\User;

public function login(Request $request)
{
    $validated = $request->validate([
        'email' => ['required', 'email'],
        'password' => ['required', 'string'],
    ]);

    $user = User::where('email', $validated['email'])->first();

    if (! $user || ! Hash::check($validated['password'], $user->password)) {
        return response()->json([
            'message' => 'Login gagal.',
        ], 401);
    }

    $token = $user->createToken('api-token')->plainTextToken;

    return response()->json([
        'message' => 'Login berhasil.',
        'token' => $token,
        'data' => $user,
    ]);
}
```

Contoh logout:

```php
public function logout(Request $request)
{
    $request->user()->currentAccessToken()->delete();

    return response()->json([
        'message' => 'Logout berhasil.',
    ]);
}
```

## Middleware Protected Endpoint

Gunakan middleware `auth:sanctum`:

```php
Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return response()->json([
        'data' => $request->user(),
    ]);
});
```

Tips:

- Endpoint protected harus menerima header `Authorization: Bearer <token>`.
- Tambahkan header `Accept: application/json` dari frontend agar error berbentuk JSON.
- Jika selalu `401`, cek token, middleware, dan konfigurasi Sanctum.

## CRUD Pattern

Pola umum CRUD:

- `GET /items`: list data.
- `POST /items`: buat data.
- `GET /items/{item}`: detail data.
- `PUT/PATCH /items/{item}`: update data.
- `DELETE /items/{item}`: hapus data.

Jika data milik user login:

```php
public function store(Request $request)
{
    $validated = $request->validate([
        'title' => ['required', 'string', 'max:120'],
    ]);

    $item = $request->user()->items()->create($validated);

    return response()->json([
        'message' => 'Data berhasil dibuat.',
        'data' => $item,
    ], 201);
}
```

Pastikan model `User` punya relasi:

```php
public function items()
{
    return $this->hasMany(Item::class);
}
```

## File Upload

Pastikan storage public tersedia:

```bash
php artisan storage:link
```

Contoh upload:

```php
public function upload(Request $request)
{
    $validated = $request->validate([
        'title' => ['required', 'string', 'max:120'],
        'image' => ['nullable', 'image', 'max:2048'],
    ]);

    $path = null;

    if ($request->hasFile('image')) {
        $path = $request->file('image')->store('uploads', 'public');
    }

    $item = Item::create([
        'title' => $validated['title'],
        'image_path' => $path,
    ]);

    return response()->json([
        'message' => 'Upload berhasil.',
        'data' => $item,
    ], 201);
}
```

Menampilkan URL file:

```php
use Illuminate\Support\Facades\Storage;

'image_url' => $item->image_path
    ? Storage::url($item->image_path)
    : null,
```

Tips:

- Simpan path relatif di database, bukan URL penuh.
- Hapus file lama saat data dihapus atau file diganti.
- Validasi ukuran file dengan `max`.
- Gunakan disk `public` untuk file yang boleh diakses browser.

## Database Relationship Tips

One-to-many:

```php
// User.php
public function items()
{
    return $this->hasMany(Item::class);
}

// Item.php
public function user()
{
    return $this->belongsTo(User::class);
}
```

Many-to-many:

```php
// User.php
public function roles()
{
    return $this->belongsToMany(Role::class)->withTimestamps();
}
```

Eager loading untuk menghindari N+1 query:

```php
$items = Item::with('user')->latest()->get();
```

Tips:

- Gunakan nama relasi yang jelas.
- Pastikan foreign key sesuai konvensi atau didefinisikan manual.
- Pakai eager loading saat response membutuhkan data relasi.
- Jangan mengembalikan relasi besar tanpa pagination.

## API Response Consistency

Format response yang mudah dipakai frontend:

```php
return response()->json([
    'message' => 'Operasi berhasil.',
    'data' => $data,
]);
```

Untuk error:

```php
return response()->json([
    'message' => 'Data tidak ditemukan.',
], 404);
```

Rekomendasi:

- Sukses list: `data`.
- Sukses create: `message` dan `data`, status `201`.
- Error validasi: biarkan format bawaan Laravel atau samakan di handler.
- Error authorization: status `401` atau `403`.
- Error not found: status `404`.

## Common Backend Bugs dan Fixes

`419 Page Expired`

- Biasanya terjadi karena route web atau CSRF.
- Untuk REST API, pastikan endpoint berada di `routes/api.php`.

`401 Unauthenticated`

- Token tidak ada, salah, atau sudah dihapus.
- Header harus `Authorization: Bearer <token>`.
- Middleware protected harus sesuai guard yang dipakai.

`403 Forbidden`

- User sudah login tetapi tidak punya akses.
- Cek policy, gate, atau pengecekan owner data.

`404 Not Found`

- Route salah, prefix berbeda, atau model binding tidak menemukan data.
- Cek `php artisan route:list`.

`422 Unprocessable Content`

- Validasi gagal.
- Cek nama field dari frontend dan aturan validasi backend.

`500 Server Error`

- Cek `storage/logs/laravel.log`.
- Jalankan dengan `APP_DEBUG=true` hanya di development.
- Cek migration, nama kolom, relasi, dan fillable.

Mass assignment error

- Tambahkan field ke `$fillable`.
- Atau isi field manual satu per satu jika perlu kontrol ketat.

File tidak bisa diakses

- Jalankan `php artisan storage:link`.
- Cek file tersimpan di disk `public`.
- Cek URL yang dikirim ke frontend.

## Checklist Sebelum Menjalankan Backend

- `.env` sudah benar.
- Database sudah dibuat.
- `composer install` sudah dijalankan.
- `php artisan key:generate` sudah dijalankan.
- `php artisan migrate` sudah berhasil.
- `php artisan storage:link` sudah dijalankan jika ada upload file.
- `php artisan route:list` menampilkan endpoint yang dibutuhkan.
- Endpoint protected diuji dengan Bearer Token.
- Response JSON konsisten dan mudah dibaca frontend.
