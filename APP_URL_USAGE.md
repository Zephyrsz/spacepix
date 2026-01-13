# APP_URL and VITE_BASE_URL Configuration Usage

## Overview
- **APP_URL**: `https://pg1.700game.com`
- **VITE_BASE_URL**: `https://pg1.700game.com` (if used)

---

## APP_URL Usage

### 1. **Configuration Definition**

Defined in `config/app.php` (line 58):
```php
'url' => env('APP_URL', 'http://localhost'),
```

### 2. **Direct Usage in Configuration Files**

#### Filesystem Configuration (`config/filesystems.php`)
```php
// Line 42
'public' => [
    'driver' => 'local',
    'root' => public_path().'/storage',
    'url' => env('APP_URL').'/storage',  // ← Used here
    'visibility' => 'public',
],
```

**Purpose**: Generates the base URL for public storage files (uploaded files, images, etc.)
- Example: `https://pg1.700game.com/storage/uploads/image.jpg`

### 3. **Laravel URL Helper Functions**

The `APP_URL` is used by Laravel's URL helper functions throughout the application:

#### `url()` Helper
Used in multiple locations:

**Game URLs** (`app/Http/Controllers/Api/Games/GameController.php`):
```php
// Line 203
'gameUrl' => url('/originals/'.$game->game_code.'/index.html?token='.$token),
```
Generates: `https://pg1.700game.com/originals/{game_code}/index.html?token={token}`

**Helper Functions** (`app/Helpers/Core.php`):
```php
// Line 1026 - Used in text checking/formatting
$url = preg_replace('#^https?://#', '', url('').'/');

// Line 1042 - File URL generation
public static function getFile($path)
{
    return url($path);
}
```

**Admin Panel** (`app/Providers/Filament/AdminPanelProvider.php`):
```php
// Line 239
->url(url('/clear'), shouldOpenInNewTab: false)

// Line 248
->url(url('/register?code='.auth()->user()->inviter_code), shouldOpenInNewTab: true)
```

#### `asset()` Helper
Used in Filament service provider:
```php
// app/Providers/FilamentServiceProvider.php
Css::make('custom-local-stylesheet', asset('css/filament.css')),
Css::make('fontawesomepro-stylesheet', asset('css/fontawesomepro.min.css')),
Js::make('fontawesomepro-script', asset('js/fontawesomepro.min.js'))->loadedOnRequest(),
```

### 4. **How Laravel Uses APP_URL**

Laravel uses `APP_URL` internally for:

1. **URL Generation**:
   - `url()` helper function
   - `asset()` helper function
   - Route URL generation
   - Queue job URLs
   - Email links

2. **Storage URLs**:
   - Public disk URLs
   - File storage URLs
   - Media URLs

3. **API URLs**:
   - Webhook callbacks
   - External service callbacks
   - OAuth redirects

4. **Artisan Commands**:
   - URL generation in console commands
   - Scheduled task URLs

### 5. **Usage in Game Provider Traits**

**KaGamingTrait** (`app/Traits/Providers/KaGamingTrait.php`):
```php
// Line 45
'l' => url('/kagaming'), // LOBBY_URL
```

**Other Provider Traits**:
- Game launch URLs
- Callback URLs
- Lobby URLs

### 6. **Important Use Cases**

1. **Storage File URLs**:
   ```php
   Storage::disk('public')->url('uploads/image.jpg');
   // Returns: https://pg1.700game.com/storage/uploads/image.jpg
   ```

2. **API Response URLs**:
   ```php
   return response()->json([
       'gameUrl' => url('/originals/game/index.html'),
   ]);
   ```

3. **Email Links**:
   ```php
   // In email templates
   <a href="{{ url('/reset-password?token='.$token) }}">Reset Password</a>
   ```

4. **Admin Panel Links**:
   ```php
   // In Filament navigation
   ->url(url('/register?code='.$code))
   ```

---

## VITE_BASE_URL Usage

### Important Note
**VITE_BASE_URL is NOT standard in Laravel + Vite projects**. 

In Laravel projects using Vite:
- Vite automatically detects the base URL from the Laravel application
- The Laravel Vite plugin handles URL resolution
- Frontend assets are served through Laravel's public directory

### If VITE_BASE_URL Exists

If `VITE_BASE_URL` is defined in your `.env`, it might be used for:

1. **Frontend API Calls**:
   ```javascript
   // In Vue.js/frontend code (if manually configured)
   const apiUrl = import.meta.env.VITE_BASE_URL;
   axios.defaults.baseURL = apiUrl;
   ```

2. **Custom Vite Configuration**:
   - Only if explicitly configured in `vite.config.js`
   - Not standard in Laravel projects

3. **Development Server Proxy**:
   - Could be used for API proxy configuration
   - Typically handled automatically by Laravel Vite plugin

### Standard Laravel + Vite Setup

In this project, Vite is configured via `laravel-vite-plugin`, which:
- Automatically uses `APP_URL` for asset URLs
- Handles hot module replacement (HMR) during development
- Builds assets to `public/build/` for production

The `vite.config.js` doesn't explicitly use `VITE_BASE_URL`:
```javascript
// vite.config.js - No VITE_BASE_URL usage
export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
        // ...
    ],
});
```

---

## Configuration Summary

### APP_URL
```env
APP_URL=https://pg1.700game.com
```

**Used in**:
- ✅ `config/app.php` - Application base URL
- ✅ `config/filesystems.php` - Storage URLs
- ✅ `url()` helper function - All URL generation
- ✅ `asset()` helper function - Asset URLs
- ✅ Game provider URLs
- ✅ Admin panel navigation
- ✅ API responses
- ✅ Email templates

### VITE_BASE_URL (if used)
```env
VITE_BASE_URL=https://pg1.700game.com
```

**Usage**:
- ⚠️ Not standard in Laravel + Vite projects
- ⚠️ Only used if manually configured in frontend code
- ✅ Typically not needed - Laravel handles this automatically

---

## Best Practices

### Setting APP_URL

1. **Development**:
   ```env
   APP_URL=http://localhost:8000
   ```

2. **Staging**:
   ```env
   APP_URL=https://staging.example.com
   ```

3. **Production**:
   ```env
   APP_URL=https://pg1.700game.com
   ```

### Important Notes

1. **Always use HTTPS in production**:
   ```env
   APP_URL=https://pg1.700game.com  # ✅ Correct
   APP_URL=http://pg1.700game.com   # ❌ Avoid (security risk)
   ```

2. **No trailing slash**:
   ```env
   APP_URL=https://pg1.700game.com     # ✅ Correct
   APP_URL=https://pg1.700game.com/    # ❌ Avoid trailing slash
   ```

3. **VITE_BASE_URL**:
   - Usually not needed in Laravel projects
   - Only add if you have specific frontend requirements
   - Laravel Vite plugin handles URLs automatically

---

## Real-World Examples from This Project

### 1. Game Launch URL
```php
// app/Http/Controllers/Api/Games/GameController.php
'gameUrl' => url('/originals/'.$game->game_code.'/index.html?token='.$token)
// Returns: https://pg1.700game.com/originals/game123/index.html?token=xyz
```

### 2. Storage File URL
```php
// config/filesystems.php
'url' => env('APP_URL').'/storage'
// Returns: https://pg1.700game.com/storage/uploads/file.jpg
```

### 3. Admin Panel Link
```php
// app/Providers/Filament/AdminPanelProvider.php
->url(url('/register?code='.auth()->user()->inviter_code))
// Returns: https://pg1.700game.com/register?code=ABC123
```

---

## Troubleshooting

### Issue: URLs showing `http://localhost` in production
**Solution**: Ensure `APP_URL` is set correctly in `.env`:
```env
APP_URL=https://pg1.700game.com
```

### Issue: Storage files returning 404
**Solution**: 
1. Check `APP_URL` is correct
2. Run `php artisan storage:link`
3. Verify file permissions

### Issue: Vite assets not loading
**Solution**: 
1. Build assets: `npm run build`
2. Clear cache: `php artisan config:clear`
3. Check `APP_URL` matches your domain

---

## Summary

- **APP_URL**: Essential - Used throughout Laravel for URL generation
- **VITE_BASE_URL**: Usually not needed - Laravel Vite plugin handles this automatically
- **Your setup**: Both set to `https://pg1.700game.com` is fine, but `VITE_BASE_URL` may not be used
