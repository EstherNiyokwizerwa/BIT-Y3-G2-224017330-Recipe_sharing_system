# Recipe Sharing System

**Student Name:** NIYOKWIZERWA Esther  
**Registration Number:** 224017330  
**Project Title:** Online Recipe Sharing System  
**Course:** Web Programming 

## Project Description

The Recipe Sharing System is a PHP and MySQL web application developed for users to register, share recipes, search content, rate and comment on recipes, and save favourites.

## Main Features

- User registration and login
- Create, edit, and delete recipes
- Upload recipe images
- Search recipes by title or ingredients
- View recipe details
- Add recipes to favourites
- Rate recipes from 1 to 5 stars
- Add comments to recipes
- Update profile information
- View personal recipe statistics

## Technologies Used

- HTML
- CSS
- JavaScript
- PHP
- MySQL
- XAMPP
- PDO for database connection

## Project Files

- `index.php`, `register.php`, `login.php`, `dashboard.php`, and `profile.php` manage the main pages.
- `add_recipe.php`, `edit_recipe.php`, `delete_recipe.php`, `view_recipe.php`, and `favorites.php` manage recipes.
- `config/schema.sql` creates the database; `config/seed.sql` provides demo data.

## Database Entities

- `users` — `user_id` (PK), username, email, password_hash, role, created_at
- `recipes` — `recipe_id` (PK), `user_id` (FK), title, ingredients, instructions, prep_time, image_url
- `ratings` — `rating_id` (PK), `recipe_id` (FK), `user_id` (FK), stars (1-5), comment
- `favorites` — `fav_id` (PK), `user_id` (FK), `recipe_id` (FK), saved_at

## Installation Steps

1. Copy the project folder into `C:\xampp\htdocs\`.
2. Start Apache and MySQL in XAMPP.
3. Open `http://localhost/phpmyadmin`.
4. Import `config/schema.sql`.
5. Optionally, import `config/seed.sql`.
6. Update database details in `config/databases.php` if required.
7. Open `http://localhost/recipe_sharing_system/`.

## Database Configuration

```php
$host = '127.0.0.1';
$dbname = 'recipe_sharing_system';
$username = 'root';
$password = '';
```

## Demo Login

Email: `alice@gmail.com`  
Password: `alice123`

The demo accounts are created when `config/seed.sql` is imported.

## How to Use

Create an account or log in, add a recipe, then browse recipes from the home page. Users can open a recipe to view details, rate it, leave a comment, or save it as a favourite.

## Security

The project validates form input, uses password hashing, prepared PDO statements, CSRF tokens, session authentication, and HTML output escaping.

## Conclusion

This project demonstrates how HTML, CSS, JavaScript, PHP, and MySQL can work together to create an interactive recipe-sharing website.
