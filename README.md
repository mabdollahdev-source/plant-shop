شپ# 🌱 Plant Shop

An online shop for houseplants and pots, built with Laravel and the TALL stack.
This project is a hands-on way to review and strengthen my Laravel fundamentals,
developed step by step with clean Git history.

> **Status:** 🚧 In development. See the roadmap below.

## Tech Stack

| Layer | Tool |
|-------|------|
| Backend | Laravel (PHP 8.2+) |
| Reactive UI | Livewire |
| Client-side interactions | Alpine.js (bundled with Livewire) |
| Styling | Tailwind CSS |
| Database | MySQL |
| Build tool | Vite |

## Planned Features

- Product catalog with categories (indoor, cactus, succulent, ...)
- Plant care attributes (light, watering, pot size) with filtering
- Product variants (pot type and size with different prices)
- Live search and filters with Livewire
- Shopping cart
- User authentication and orders
- Admin panel for managing products and orders

## Roadmap

- [x] Project setup and GitHub repository
- [ ] Frontend setup (Tailwind, Livewire, Alpine)
- [ ] Products and categories (migrations, models, relationships)
- [ ] Product list and detail pages (Blade + Livewire)
- [ ] Admin panel and validation
- [ ] Shopping cart
- [ ] Authentication and orders
- [ ] Tests and deployment

## Getting Started

**Requirements:** PHP 8.2+, Composer, Node.js and npm, MySQL.

```bash
# 1. Clone the repository
git clone https://github.com/mabdollahdev-source/plant-shop.git
cd plant-shop

# 2. Install dependencies
composer install
npm install

# 3. Set up the environment
cp .env.example .env
php artisan key:generate

# 4. Configure your database in .env, then run migrations
php artisan migrate

# 5. Start the development servers (two terminals)
php artisan serve
npm run dev
```

The app will be available at `http://localhost:8000`.

## Git Workflow

- One branch per feature, for example `feature/products`
- Commit messages follow Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`
- Every feature is merged into `main` through a Pull Request

## Author

**Mabdollah** — aspiring Laravel developer.
GitHub: [@mabdollahdev-source](https://github.com/mabdollahdev-source)
