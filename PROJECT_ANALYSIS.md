# SpacePIX Project Analysis

## Overview
SpacePIX is a comprehensive online gaming/casino platform built with Laravel backend and Vue.js frontend. The system supports multiple game providers, payment gateways, affiliate programs, and real-time features.

---

## Technology Stack

### Backend
- **Framework**: Laravel 10 (PHP 8.1+)
- **Admin Panel**: Filament 3.x
- **Authentication**: 
  - Laravel Sanctum (API)
  - JWT Auth (tymon/jwt-auth)
  - Social Authentication (Laravel Socialite)
- **Authorization**: Spatie Laravel Permission (Role-based permissions)
- **Database**: MySQL (default)
- **Real-time**: 
  - Laravel WebSockets (Beyondcode)
  - Pusher (optional)
- **Modules System**: nwidart/laravel-modules
- **Queue**: Laravel Queue System
- **Testing**: PHPUnit

### Frontend
- **Framework**: Vue 3
- **Build Tool**: Vite
- **UI Framework**: 
  - Tailwind CSS 3.x
  - Flowbite 2.0 (Component library)
- **State Management**: Pinia
- **Router**: Vue Router 4
- **HTTP Client**: Axios
- **Additional Libraries**:
  - Laravel Echo (WebSockets)
  - Vue Stripe
  - GSAP (Animations)
  - Howler.js (Audio)
  - PIXI.js (Graphics/Canvas)
  - QR Code Vue3
  - Vue Toastification
  - Vue3 Carousel
  - Moment.js (Date handling)

### Payment Gateways
- Stripe
- SuitPay
- BSPay

### Game Providers
- Vibra Casino
- Salsa
- Kagaming
- PlayFiver
- And more (Slotegrator compatible)

---

## Main Modules

### 1. **Games Management**
- **Location**: `app/Models/Game.php`, `app/Http/Controllers/Api/Games/`
- **Features**:
  - Multiple game provider integration
  - Game categories and filtering
  - Game favorites and likes
  - Game reviews
  - Featured games
  - Search functionality
  - Game statistics (views, RTP, etc.)

### 2. **User Management**
- **Location**: `app/Models/User.php`, `app/Filament/Resources/UserResource/`
- **Features**:
  - User registration and authentication
  - Profile management
  - Avatar uploads
  - User roles and permissions
  - User banning/moderation
  - Social login integration

### 3. **Wallet & Financial System**
- **Location**: `app/Models/Wallet.php`, `app/Http/Controllers/Api/Wallet/`
- **Features**:
  - Deposits and withdrawals
  - Multiple payment gateways
  - Transaction history
  - Wallet balance management
  - Currency support
  - Payment status tracking

### 4. **Affiliate System**
- **Location**: `app/Filament/Resources/AffiliateWithdrawResource/`, `app/Models/AffiliateHistory.php`
- **Features**:
  - Referral system
  - Commission tracking
  - Revenue share
  - CPA tracking
  - Affiliate withdrawal requests
  - Multi-level affiliate support

### 5. **VIP System**
- **Location**: `app/Models/Vip.php`, `app/Models/VipUser.php`
- **Features**:
  - Tiered VIP levels
  - VIP benefits and rewards
  - VIP progression tracking

### 6. **Missions & Gamification**
- **Location**: `app/Models/Mission.php`, `app/Http/Controllers/Api/Missions/`
- **Features**:
  - Mission system
  - User mission tracking
  - Rewards for mission completion

### 7. **Spin/Wheel System**
- **Location**: `app/Models/SpinConfigs.php`, `app/Http/Controllers/Api/Landing/`
- **Features**:
  - Lucky wheel/spin game
  - Configurable rewards
  - Spin history tracking

### 8. **Admin Panel (Filament)**
- **Location**: `app/Filament/`
- **Features**:
  - User management
  - Game management
  - Financial management (deposits, withdrawals)
  - Settings management
  - Banner management
  - Provider management
  - Role & permission management
  - Affiliate management
  - Dashboard widgets
  - Custom pages with sidebar

### 9. **Settings & Configuration**
- **Location**: `app/Models/Setting.php`, `app/Filament/Resources/SettingResource/`
- **Features**:
  - System-wide settings
  - Email configuration
  - Payment gateway settings
  - Bonus settings
  - Limits and fees
  - Currency settings

### 10. **Real-time Features**
- **Location**: `config/websockets.php`, `app/Events/`
- **Features**:
  - WebSocket support for real-time updates
  - Broadcasting events
  - Real-time notifications
  - Live game events

---

## Technical Architecture

### Application Structure

```
SpacePIX/
├── app/
│   ├── Console/          # Artisan commands
│   ├── Events/           # Event classes
│   ├── Filament/         # Admin panel resources
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/      # API controllers
│   │   │   ├── Games/    # Game-specific controllers
│   │   │   ├── Gateway/  # Payment gateway controllers
│   │   │   └── Provider/ # Game provider controllers
│   │   └── Middleware/   # Custom middleware
│   ├── Livewire/         # Livewire components
│   ├── Models/           # Eloquent models
│   ├── Providers/        # Service providers
│   └── Traits/           # Reusable traits
├── config/               # Configuration files
├── database/
│   ├── migrations/       # Database migrations
│   ├── seeders/          # Database seeders
│   └── factories/        # Model factories
├── public/               # Public assets
│   ├── index.html        # Vue.js SPA entry point
│   └── build/            # Compiled assets
├── resources/
│   ├── css/              # Stylesheets
│   ├── js/               # JavaScript/Vue source
│   └── views/            # Blade templates
├── routes/
│   ├── api.php           # API routes
│   ├── web.php           # Web routes
│   └── groups/           # Route groups
└── tests/                # PHPUnit tests
```

### Architecture Patterns

1. **MVC (Model-View-Controller)**
   - Laravel's standard MVC pattern
   - Controllers handle HTTP requests
   - Models represent database entities
   - Views are handled by Vue.js (SPA) and Blade (admin)

2. **API-First Architecture**
   - RESTful API endpoints
   - JWT authentication for API
   - Separate API routes in `routes/api.php`

3. **Admin Panel (Filament)**
   - Resource-based admin interface
   - Widget-based dashboards
   - Custom pages with sidebar

4. **Modular Structure** (Prepared for modules)
   - Uses nwidart/laravel-modules
   - Configurable module system
   - Module activation via `modules_statuses.json`

5. **Event-Driven Architecture**
   - Events for game wins, bets, notifications
   - WebSocket broadcasting
   - Real-time updates

6. **Trait-Based Code Reuse**
   - 74+ traits for common functionality
   - Reusable business logic

### Database Structure

Key Models:
- `users` - User accounts
- `games` - Game catalog
- `wallets` - User wallets
- `transactions` - Financial transactions
- `deposits` - Deposit requests
- `withdrawals` - Withdrawal requests
- `affiliate_history` - Affiliate tracking
- `missions` - Mission definitions
- `vips` - VIP tier definitions
- `providers` - Game providers
- `gateways` - Payment gateways
- `settings` - System settings

### Authentication Flow

1. **Frontend (Vue.js SPA)**: 
   - JWT token-based authentication
   - Token stored in localStorage/cookies
   - API calls with Bearer token

2. **Admin Panel (Filament)**:
   - Laravel's default authentication
   - Role-based access control
   - Filament user interface

3. **Social Authentication**:
   - Laravel Socialite integration
   - OAuth providers support

---

## How to Start the Project

### Prerequisites

1. **PHP**: 8.1 or higher
   - Required extensions: `curl`, `intl`, `libxml`, `simplexml`, `zip`
2. **Composer**: Latest version
3. **Node.js**: 16.x or higher (for frontend)
4. **MySQL**: 5.7+ or MariaDB 10.3+
5. **NPM/Yarn**: For frontend dependencies

### Installation Steps

#### 1. Clone and Setup

```bash
cd /Users/roger.wei/pj/pj_rc/SpacePIX@ChinaCode.com/SpacePIX
```

#### 2. Install PHP Dependencies

```bash
composer install
```

#### 3. Install Node Dependencies

```bash
npm install
```

#### 4. Environment Configuration

Create `.env` file (copy from `.env.example` if available, or create manually):

```bash
# If .env.example exists
cp .env.example .env

# Generate application key
php artisan key:generate
```

Required `.env` variables:
```env
APP_NAME=SpacePIX
APP_ENV=local
APP_KEY=base64:... (generated by key:generate)
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=spacepix
DB_USERNAME=root
DB_PASSWORD=

# JWT Configuration
JWT_SECRET=your-jwt-secret
JWT_TTL=60

# WebSocket Configuration (if using)
PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=

# Payment Gateway Keys
STRIPE_KEY=
STRIPE_SECRET=
SUITPAY_KEY=
SUITPAY_SECRET=

# Mail Configuration
MAIL_MAILER=smtp
MAIL_HOST=
MAIL_PORT=
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=
MAIL_FROM_ADDRESS=
```

#### 5. Database Setup

```bash
# Create database
mysql -u root -p
CREATE DATABASE spacepix CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
EXIT;

# Run migrations
php artisan migrate

# (Optional) Run seeders
php artisan db:seed
```

#### 6. Storage Setup

```bash
# Create symbolic link for storage
php artisan storage:link
```

#### 7. Build Frontend Assets

**For Development:**
```bash
npm run dev
```

**For Production:**
```bash
npm run build
```

#### 8. Start Development Servers

**Terminal 1 - Laravel Server:**
```bash
php artisan serve
# Application will run on http://localhost:8000
```

**Terminal 2 - Frontend Dev Server (if using Vite in dev mode):**
```bash
npm run dev
# Vite dev server runs on http://localhost:5173
```

**Terminal 3 - WebSocket Server (if using Laravel WebSockets):**
```bash
php artisan websockets:serve
# WebSocket server runs on port 6001 (default)
```

**Terminal 4 - Queue Worker (if using queues):**
```bash
php artisan queue:work
```

#### 9. Access the Application

- **Frontend (Vue.js SPA)**: `http://localhost:8000` or `http://localhost:5173` (if Vite dev server)
- **Admin Panel (Filament)**: `http://localhost:8000/admin` (default)
- **API**: `http://localhost:8000/api`

### Additional Configuration

#### Create Admin User

You may need to create an admin user. Check if there's a seeder:

```bash
php artisan db:seed --class=AdminUserSeeder
```

Or create manually via Tinker:
```bash
php artisan tinker
```

```php
$user = \App\Models\User::create([
    'name' => 'Admin',
    'email' => 'admin@example.com',
    'password' => bcrypt('password'),
    'is_admin' => true,
]);

$user->assignRole('admin'); // If using roles
```

#### Permissions Setup

```bash
# Publish permissions (if needed)
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"

# Cache permissions
php artisan permission:cache-reset
```

#### Filament Panel Setup

The admin panel is configured in `config/filament.php`. Access URL and authentication are handled automatically.

#### Queue Configuration

If using queues, ensure your `.env` has:
```env
QUEUE_CONNECTION=database
# or
QUEUE_CONNECTION=redis
```

### Common Commands

```bash
# Clear all caches
php artisan optimize:clear

# Cache configuration
php artisan config:cache

# Cache routes
php artisan route:cache

# Cache views
php artisan view:cache

# Run migrations
php artisan migrate

# Rollback migrations
php artisan migrate:rollback

# Create migration
php artisan make:migration create_table_name

# Create model
php artisan make:model ModelName

# Create controller
php artisan make:controller ControllerName

# Run tests
php artisan test
# or
vendor/bin/phpunit
```

### Troubleshooting

1. **Permission Errors**: 
   ```bash
   chmod -R 775 storage bootstrap/cache
   chown -R www-data:www-data storage bootstrap/cache
   ```

2. **Composer Memory Error**:
   ```bash
   COMPOSER_MEMORY_LIMIT=-1 composer install
   ```

3. **Node Modules Issues**:
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

4. **Vite Build Issues**:
   ```bash
   npm run clean
   npm run build
   ```

5. **Database Connection Issues**:
   - Check `.env` database credentials
   - Ensure MySQL is running
   - Verify database exists

---

## Development Workflow

1. **Backend Development**: 
   - Use Laravel standard practices
   - Controllers in `app/Http/Controllers/`
   - Models in `app/Models/`
   - Migrations in `database/migrations/`

2. **Frontend Development**:
   - Vue components in `resources/js/`
   - Styles in `resources/css/`
   - Use `npm run dev` for hot-reload development

3. **Admin Panel Development**:
   - Filament resources in `app/Filament/Resources/`
   - Custom pages in `app/Filament/Pages/`
   - Widgets in `app/Filament/Widgets/`

4. **API Development**:
   - API routes in `routes/api.php` and `routes/groups/api/`
   - API controllers in `app/Http/Controllers/Api/`
   - Use JWT middleware for protected routes

---

## Key Features Summary

✅ Multi-provider game integration  
✅ JWT-based API authentication  
✅ Role-based access control  
✅ Wallet and payment system  
✅ Affiliate program  
✅ VIP system  
✅ Mission/gamification system  
✅ Real-time WebSocket support  
✅ Filament admin panel  
✅ Vue.js SPA frontend  
✅ Social authentication  
✅ Multi-currency support  
✅ Responsive design with Tailwind CSS  

---

## Notes

- The project uses **nwidart/laravel-modules** but no active modules were found in the `Modules/` directory. The system is prepared for modular architecture.
- Frontend appears to be a Vue.js SPA served from `public/index.html`
- The application supports multiple languages (English, Spanish, Portuguese)
- Uses Laravel WebSockets for real-time features
- Admin panel is built with Filament 3.x
