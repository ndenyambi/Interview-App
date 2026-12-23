# Interview App

A quiz-based interview-preparation platform: users answer timed questions, with mobile-money (MeSomb) payments gating access, and an admin dashboard for managing quizzes, questions and transactions.

## Tech stack

- **Backend:** Laravel (PHP), Sanctum for auth, Inertia.js for the frontend bridge
- **Payments:** MeSomb mobile money integration
- **Database:** MySQL (migrations for users, quizzes, questions, transactions, admins)

## Key features

- Quiz/question bank with timed sessions
- Mobile-money payment flow to unlock quizzes
- Admin dashboard (`AdminController`) for managing content and reviewing transactions
- Token-based API auth via Sanctum

## Running it locally

```bash
composer install
cp .env.example .env
php artisan key:generate
# configure DB_* and MESOMB_* in .env
php artisan migrate
npm install && npm run dev
php artisan serve
```

---
Developed by Nfor Nde Nyambi — https://nde.ndetek.com
