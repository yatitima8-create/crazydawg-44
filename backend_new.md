# Backend - Catatan Cepat dan Referensi Kode

Dokumen ini dipakai sebagai referensi cepat saat mengubah backend Laravel di folder `backend`. Teori dipangkas; bagian utama berisi kode full file yang paling sering dibuka saat mengubah API.

## Alur Singkat

- API utama berada di `routes/api.php`.
- Prefix endpoint adalah `/api/v1`.
- Login membuat token Sanctum.
- Endpoint protected memakai middleware `auth:sanctum`.
- User aktif dibaca dengan `$request->user()`.
- Upload file disimpan ke disk `public`.
- File public diakses lewat `/storage/{file_path}`.

## Struktur File Utama

```text
backend/
├── routes/api.php
├── app/Http/Controllers/Api/
│   ├── AuthController.php
│   ├── PostController.php
│   ├── UserController.php
│   └── FollowController.php
├── app/Models/
│   ├── User.php
│   ├── Post.php
│   ├── Attachment.php
│   └── Follow.php
└── database/migrations/
    ├── create_users_table.php
    ├── create_posts_table.php
    ├── create_attachments_table.php
    ├── create_follows_table.php
    └── create_personal_access_tokens_table.php
```

## `routes/api.php`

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

## `app/Http/Controllers/Api/AuthController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

class AuthController extends Controller
{
    public function register(Request $request)
    {
        $validated = $request->validate([
            'username' => 'required|string|max:30|unique:users',
            'name' => 'required|string|max:100',
            'password' => 'required|string|min:6',
        ]);

        $user = User::create([
            'username' => $validated['username'],
            'name' => $validated['name'],
            'password' => Hash::make($validated['password']),
        ]);

        return response()->json(['message' => 'Registrasi Berhasil', 'user' => $user], 201);
    }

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

    public function logout(Request $request)
    {
        $request->user()->currentAccessToken()->delete();
        return response()->json(['message' => 'Logout Berhasil']);
    }
}
```

## `app/Http/Controllers/Api/PostController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Post;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;

class PostController extends Controller
{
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
}
```

## `app/Http/Controllers/Api/UserController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;

class UserController extends Controller
{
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
}
```

## `app/Http/Controllers/Api/FollowController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Http\Request;

class FollowController extends Controller
{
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

    public function following(Request $request)
    {
        $following = $request->user()->following()->get();
        return response()->json(['data' => $following]);
    }
}
```

## `app/Models/User.php`

```php
<?php

namespace App\Models;

use Laravel\Sanctum\HasApiTokens;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;

    protected $fillable = [
        'username',
        'name',
        'password',
        'bio',
        'profile_pict',
        'is_private'
    ];

    protected $appends = ['profile_photo_url'];

    public function getProfilePhotoUrlAttribute()
    {
        if ($this->profile_pict) {
            if (filter_var($this->profile_pict, FILTER_VALIDATE_URL)) {
                return $this->profile_pict;
            }
            return url('storage/' . $this->profile_pict);
        }
        return 'https://ui-avatars.com/api/?name=' . urlencode($this->username) . '&background=random';
    }

    protected $hidden = [
        'password'
    ];

    protected $casts = [
        'is_private' => 'boolean',
    ];

    public function posts()
    {
        return $this->hasMany(Post::class);
    }

    public function following()
    {
        return $this->belongsToMany(User::class, 'follows', 'follower_id', 'following_id')
                    ->withTimestamps();
    }

    public function followers()
    {
        return $this->belongsToMany(User::class, 'follows', 'following_id', 'follower_id')
                    ->withTimestamps();
    }

    public function isFollowing($userId)
    {
        return $this->following()->where('following_id', $userId)->exists();
    }
}
```

## `app/Models/Post.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
#[Fillable(['user_id', 'content'])]

class Post extends Model
{
    use HasFactory;

    protected $fillable = ['user_id', 'caption'];

    public function user()
    {
        return $this->belongsTo(User::class);
    }

    public function attachments()
    {
        return $this->hasMany(Attachment::class);
    }
}
```

## `app/Models/Attachment.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
#[Fillable(['post_id', 'file_path', 'mime_type', 'file_size'])]

class Attachment extends Model
{
    use HasFactory;

    protected $fillable = [
        'post_id', 'file_path', 'mime_type'
    ];

    public function post() {
        return $this->belongsTo(Post::class);
    }
}
```

## `app/Models/Follow.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
#[Fillable(['follower_id', 'following_id'])]

class Follow extends Model
{
    use HasFactory;

    protected $fillable = ['following_id', 'follower_id'];

    protected $table = 'follow';
}
```

## Migration `create_users_table`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{

    public function up(): void
    {
        Schema::create('users', function (Blueprint $table) {
            $table->id();
            $table->string('username')->unique();
            $table->string('name');
            $table->string('password');
            $table->text('bio')->nullable();
            $table->string('profile_pict')->nullable();
            $table->boolean('is_private')->default(false);
            $table->timestamps();
        });

        Schema::create('password_reset_tokens', function (Blueprint $table) {
            $table->string('email')->primary();
            $table->string('token');
            $table->timestamp('created_at')->nullable();
        });

        Schema::create('sessions', function (Blueprint $table) {
            $table->string('id')->primary();
            $table->foreignId('user_id')->nullable()->index();
            $table->string('ip_address', 45)->nullable();
            $table->text('user_agent')->nullable();
            $table->longText('payload');
            $table->integer('last_activity')->index();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('users');
        Schema::dropIfExists('password_reset_tokens');
        Schema::dropIfExists('sessions');
    }
};
```

## Migration `create_posts_table`

```php
<?php

use App\Models\User;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();
            $table->foreignIdFor(User::class)->constrained()->cascadeOnDelete()->cascadeOnUpdate();
            $table->text('caption')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```

## Migration `create_attachments_table`

```php
<?php

use App\Models\Post;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('attachments', function (Blueprint $table) {
            $table->id();
            $table->foreignIdFor(Post::class)->constrained()->cascadeOnDelete()->cascadeOnUpdate();
            $table->string('file_path');
            $table->string('mime_type');
            $table->integer('file_size');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('attachments');
    }
};
```

## Migration `create_follows_table`

```php
<?php

use App\Models\User;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('follows', function (Blueprint $table) {
            $table->id();
            $table->foreignIdFor(User::class, 'follower_id')->constrained()->cascadeOnDelete()->cascadeOnUpdate();
            $table->foreignIdFor(User::class, 'following_id')->constrained()->cascadeOnDelete()->cascadeOnUpdate();
            $table->timestamps();
            $table->unique(['following_id','follower_id']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('follows');
    }
};
```

## Migration `create_personal_access_tokens_table`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('personal_access_tokens', function (Blueprint $table) {
            $table->id();
            $table->morphs('tokenable');
            $table->text('name');
            $table->string('token', 64)->unique();
            $table->text('abilities')->nullable();
            $table->timestamp('last_used_at')->nullable();
            $table->timestamp('expires_at')->nullable()->index();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('personal_access_tokens');
    }
};
```

## Seeder dan Factory

`database/seeders/DatabaseSeeder.php`

```php
<?php

namespace Database\Seeders;

use App\Models\User;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    public function run(): void
    {
        User::factory()->create([
            'name' => 'Test User',
            'email' => 'test@example.com',
        ]);
    }
}
```

`database/factories/UserFactory.php`

```php
<?php

namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * @extends Factory<User>
 */
class UserFactory extends Factory
{
    /**
     * The current password being used by the factory.
     */
    protected static ?string $password;

    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    /**
     * Indicate that the model's email address should be unverified.
     */
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

## Debug Cepat

- `401`: token tidak ada, salah, atau tidak dikirim sebagai Bearer Token.
- `403`: user aktif bukan pemilik data yang ingin dihapus/diubah.
- `404`: `findOrFail` atau `firstOrFail` tidak menemukan ID/username.
- `422`: field request tidak cocok dengan validasi controller.
- Upload gagal: cek `image`, `profile_pict`, ukuran 2048 KB, mime `jpeg/png/jpg`, dan `php artisan storage:link`.
- Seeder gagal: factory masih mengirim `email`, sedangkan tabel `users` tidak punya kolom `email`.
- Attachment `file_size` tidak tersimpan: `$fillable` model `Attachment` belum memasukkan `file_size`.
- Model `Follow` langsung error: migration membuat tabel `follows`, tetapi model memakai `$table = 'follow'`.
- Register frontend tidak mendapat token: endpoint register backend saat ini belum mengembalikan token.
