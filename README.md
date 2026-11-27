# Recipe Sharing System

**Student:** NIYOKWIZERWA Esther  
**Registration Number:** 224017330  
**Course:** Web Programming  
**Project:** Online Recipe Sharing System

## Summary

A PHP/MySQL recipe-sharing application for registration and login, recipe CRUD operations, search, ratings, comments, favourites, and profile management. It uses PDO prepared statements, password hashing, sessions, CSRF protection, form validation, and HTML escaping.

## Technologies

- HTML5, CSS3, JavaScript
- PHP
- MySQL/MariaDB
- PDO
- XAMPP (Apache and MySQL)

## Setup

1. Copy the project to `C:\xampp\htdocs\recipe_sharing_system`.
2. Start Apache and MySQL in XAMPP.
3. Open `http://localhost/phpmyadmin`.
4. Import `config/schema.sql`, then `config/seed.sql`.
5. Confirm database settings in `config/databases.php`.
6. Open `http://localhost/recipe_sharing_system/`.

## Database Credentials

```php
$host = '127.0.0.1';
$port = '3306';
$dbname = 'recipe_sharing_system';
$username = 'root';
$password = '';
```

## Demo Accounts

| Email | Password | Role |
| --- | --- | --- |
| `esther@example.com` | `Recipe123!` | Administrator |
| `alice@example.com` | `Recipe123!` | User |
| `john@example.com` | `Recipe123!` | User |

## Database Tables

| Table | Purpose |
| --- | --- |
| `users` | Accounts, password hashes, and roles |
| `recipes` | Recipe details and owner |
| `ratings` | One rating/comment per user and recipe |
| `favorites` | Recipes saved by users |

## Main Routes

| Route | Access | Purpose |
| --- | --- | --- |
| `index.php` | Public | Search and browse recipes |
| `register.php` | Public | Register |
| `login.php` | Public | Log in |
| `logout.php` | Logged-in | Log out |
| `dashboard.php` | Logged-in | Manage owned recipes |
| `add_recipe.php` | Logged-in | Create recipe |
| `edit_recipe.php?id=<id>` | Recipe owner | Edit recipe |
| `delete_recipe.php` | Recipe owner | Delete recipe by POST |
| `view_recipe.php?id=<id>` | Public | View details |
| `rate_recipe.php` | Logged-in | Add or update rating/comment |
| `favorites.php` | Logged-in | Manage favourites |
| `profile.php` | Logged-in | Update profile |

## Test Plan

| ID | Type | Test | Expected result |
| --- | --- | --- | --- |
| TC-01 | Happy | Import both SQL files | Database and demo data are created |
| TC-02 | Happy | Register with valid unique details | Account is created and user is logged in |
| TC-03 | Happy | Log in with `alice@example.com` / `Recipe123!` | User is authenticated |
| TC-04 | Happy | Add a complete recipe | Recipe appears in dashboard and catalogue |
| TC-05 | Happy | Edit an owned recipe | Updated details are saved |
| TC-06 | Happy | Delete an owned recipe | Recipe and linked data are removed |
| TC-07 | Happy | Search by title or ingredient | Matching recipes are displayed |
| TC-08 | Happy | Add and remove a favourite | Favourite is added, then removed |
| TC-09 | Happy | Submit a 1-5 star rating and comment | Rating/comment is saved once per user and recipe |
| TC-10 | Happy | Update profile with valid details | Profile changes are saved |
| TC-11 | Happy | Log out | Session ends and protected routes require login |
| TC-12 | Failure | Register an existing email or username | Registration is rejected |
| TC-13 | Failure | Enter an incorrect login password | Login is rejected; no session is created |
| TC-14 | Failure | Submit mismatched or incomplete registration data | Validation error appears; account is not created |
| TC-15 | Failure | Open `dashboard.php` while logged out | User is redirected to login |
| TC-16 | Failure | Edit/delete another user's recipe | Operation is rejected; recipe remains unchanged |
| TC-17 | Failure | Submit missing or invalid recipe fields | Recipe is not saved; validation feedback appears |
| TC-18 | Failure | Submit a rating outside 1-5 | Invalid rating is rejected |
| TC-19 | Failure | Search for text with no matches | Empty/no-match state is displayed |
| TC-20 | Failure | Stop MySQL or use wrong credentials | A safe database connection error is shown |

## Test Evidence

Record the date, result, and screenshot or short explanation for every test case.

| Date | Test ID | Result | Evidence |
| --- | --- | --- | --- |
| YYYY-MM-DD | TC-01 to TC-20 | Pass/Fail | Screenshot or test log |

## Troubleshooting

- **Database error:** Import `schema.sql`, start MySQL, and verify `config/databases.php`.
- **Login failure:** Use `alice@example.com` and `Recipe123!` after importing `seed.sql`.
- **Page not found:** Confirm the project is inside `C:\xampp\htdocs\recipe_sharing_system`.
- **Missing styles or images:** Access the site through `http://localhost/recipe_sharing_system/`.
