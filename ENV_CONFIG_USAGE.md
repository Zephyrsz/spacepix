# APP_ENV and APP_DEBUG Configuration Usage

## Overview
These are typically **line 6 and 7** in a standard Laravel `.env` file:
- **Line 6**: `APP_ENV=local` (or `production`, `staging`, etc.)
- **Line 7**: `APP_DEBUG=true` (or `false`)

## Configuration Definition

Both values are defined in `config/app.php`:

### APP_ENV
```php
// config/app.php (line 32)
'env' => env('APP_ENV', 'production'),
```

### APP_DEBUG
```php
// config/app.php (line 45)
'debug' => (bool) env('APP_DEBUG', false),
```

## Usage in the Application

### 1. **Laravel Framework Core Usage**

These values are primarily used by Laravel's core framework, not directly in application code. They control:

#### APP_ENV (Environment)
- **Error handling behavior**
- **Caching strategies**
- **Service provider loading**
- **Configuration behavior**
- **Database connection (can load `.env.APP_ENV` files)**
- **Logging levels**

**Accessed via**: `config('app.env')` or `app()->environment()`

#### APP_DEBUG (Debug Mode)
- **Error page display**:
  - `true`: Shows detailed stack traces, error messages, and debugging information
  - `false`: Shows generic error pages (production-safe)
- **Exception handling behavior**
- **Development tools visibility** (Laravel Debugbar, Telescope, etc.)

**Accessed via**: `config('app.debug')`

### 2. **Framework-Level Usage Examples**

#### Exception Handler
Laravel's exception handler uses `APP_DEBUG` to determine error display:
```php
// vendor/laravel/framework/src/Illuminate/Foundation/Exceptions/Handler.php
if (! $this->isHttpException($e) && config('app.debug')) {
    // Show detailed error
}
```

#### WebSocket Configuration
In this project, Laravel WebSockets uses `APP_ENV`:
```php
// vendor/beyondcode/laravel-websockets/src/Console/StartWebSocketServer.php
'verify_peer' => config('app.env') === 'production',
```

#### Filament Admin Panel
Filament uses `APP_ENV` for authentication behavior:
```php
// vendor/filament/filament/src/Http/Middleware/Authenticate.php
(config('app.env') !== 'local'),
```

#### Livewire Components
Livewire uses `APP_DEBUG` for development features:
- Debug mode affects asset loading (`livewire.js` vs `livewire.min.js`)
- Profiling and performance monitoring

### 3. **Testing Configuration**

In `phpunit.xml`:
```xml
<env name="APP_ENV" value="testing"/>
```
This ensures tests run in a testing environment regardless of `.env` file.

### 4. **Application Code Access Patterns**

While not directly used in the application code, you can access these values:

```php
// Get environment
$env = config('app.env');           // 'local', 'production', etc.
$isProduction = app()->environment('production');

// Get debug mode
$debug = config('app.debug');       // true or false
```

### 5. **Real-World Usage Examples**

#### Conditional Behavior Based on Environment
```php
if (config('app.env') === 'local') {
    // Development-only code
}

if (config('app.debug')) {
    // Debug-only features
    Log::debug('Debug information');
}
```

#### Error Handling
```php
// In exception handler (app/Exceptions/Handler.php)
public function render($request, Throwable $e)
{
    if (config('app.debug')) {
        return parent::render($request, $e); // Detailed error
    }
    return response()->view('errors.500', [], 500); // Generic error
}
```

## Important Notes

### APP_ENV Values
Common values:
- `local` - Local development
- `staging` - Staging server
- `production` - Production server
- `testing` - When running tests

### APP_DEBUG Security Warning
⚠️ **CRITICAL**: Always set `APP_DEBUG=false` in production!
- When `true`, it exposes:
  - Stack traces
  - Database credentials (in queries)
  - File paths
  - Configuration details
  - Security-sensitive information

### Best Practices
```env
# Development
APP_ENV=local
APP_DEBUG=true

# Production
APP_ENV=production
APP_DEBUG=false
```

## How Laravel Uses These Internally

1. **Bootstrap Process**: Determines which services to load
2. **Error Reporting**: Controls error detail level
3. **Caching**: Environment affects cache behavior
4. **Service Providers**: Can conditionally load based on environment
5. **Configuration**: Can override config based on environment
6. **Logging**: Different log levels per environment

## Summary

- **APP_ENV**: Controls the application environment (local, production, etc.)
- **APP_DEBUG**: Controls error detail level (true = detailed, false = generic)
- **Defined in**: `config/app.php`
- **Used by**: Laravel framework core, exception handling, and various packages
- **Access in code**: `config('app.env')` and `config('app.debug')`
- **Critical**: Always set `APP_DEBUG=false` in production for security
