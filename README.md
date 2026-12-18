# MyDay eCommerce

MyDay eCommerce is a full-stack e-commerce and administration project built with PHP, MySQL, HTML, CSS, JavaScript, and Bootstrap. It provides a storefront, customer registration and login, product browsing, shopping cart and checkout pages, order history, and a separate admin control panel for managing users, categories, and products.

## Features

### Storefront
- Home page with promotional sliders and featured products
- Product, category, sub-category, and product detail pages
- Customer registration and login
- Shopping cart with quantity, price, and subtotal updates
- Checkout and order confirmation flow
- Customer profile editing and order history
- Contact page and multilingual language templates

### Admin Control Panel
- Admin login
- Dashboard
- User management: add, view, update, and delete users
- Category management: add, view, update, and delete categories
- Product management: add, view, update, and delete products
- Admin profile management
- Separate logout flow

## Technology Stack

- **Backend:** PHP
- **Database:** MySQL
- **PHP database APIs:** mysqli and PDO
- **Frontend:** HTML5, CSS3, JavaScript
- **CSS frameworks:** Bootstrap 4 and Bootstrap 5
- **JavaScript libraries:** jQuery, AOS, Owl Carousel, Magnific Popup, Waypoints, Stellar, and Scrollax
- **Web server:** Apache or another PHP-compatible server

## Project Structure

```text
project-05/
|-- index.php                 # Main storefront entry point
|-- header.php                # Shared storefront header
|-- Nav.php                   # Storefront navigation
|-- footer.php                # Shared storefront footer
|-- loginpage.php             # Customer login
|-- reg.php                   # Customer registration
|-- logout.php                # Storefront logout
|-- config.php                # Customer-side mysqli database connection
|-- admin_cp/                 # Admin control panel
|-- User/                     # Customer profile and orders
|-- pages/                    # Product and category browsing
|-- final_page/               # Cart, checkout, and order completion
|-- contact_us/               # Contact form
|-- about/                    # About page
|-- includes/                 # Shared templates, functions, and languages
|-- css/                      # Stylesheets
|-- scss/                     # Bootstrap SCSS sources
|-- js/                       # JavaScript files
|-- images/                   # Storefront images
|-- layout/                   # Shared layout assets
|-- fonts/                    # Icon and web fonts
|-- LICENSE                   # MIT License
`-- README.md
```

## Requirements

- PHP 7.4 or newer
- MySQL 5.7+ or MariaDB 10.2+
- Apache or a PHP-compatible local server
- PHP extensions:
  - `mysqli`
  - `pdo_mysql`
- A web browser

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/appengineer7/project-05.git
cd project-05
```

### 2. Place the project in a web server directory

For XAMPP, copy the project into:

```text
C:\xampp\htdocs\project-05
```

For macOS/Linux Apache environments, place it in your configured document root, or start PHP's development server from the project directory:

```bash
php -S localhost:8000
```

### 3. Create the databases

The project currently uses two database names:

| File | Database |
|---|---|
| `config.php` | `shop` |
| `admin_cp/connect.php` | `e_shop` |

Create both databases in phpMyAdmin or MySQL:

```sql
CREATE DATABASE shop;
CREATE DATABASE e_shop;
```

Both databases must contain the tables used by the application. The source code references the following tables:

- `users`
- `admins`
- `categories`
- `sub_categories`
- `products`
- `comments`
- `orders`
- `order_items`
- `cart`

No SQL migration or database dump is currently included in this repository. Import or create the tables manually according to the column names used in the PHP files.

### 4. Configure database connections

Customer-side connection in `config.php`:

```php
$server = "localhost";
$user = "root";
$pass = "";
$database = "shop";
```

Admin-side PDO connection in `admin_cp/connect.php`:

```php
$dsn = 'mysql:host=localhost;dbname=e_shop';
$user = 'root';
```

Update the host, username, password, and database names for your local MySQL setup. Do not commit real production credentials.

### 5. Run the application

Using Apache/XAMPP:

```text
http://localhost/project-05/
```

Using PHP's development server:

```text
http://localhost:8000/
```

## Application Routes

| Purpose | URL |
|---|---|
| Storefront | `/index.php` |
| Customer registration | `/reg.php` |
| Customer login | `/loginpage.php` |
| Customer profile | `/User/info.php` |
| Customer orders | `/User/orders.php` |
| Shopping cart | `/final_page/cart.php` |
| Checkout | `/final_page/checkout.php` |
| Contact | `/contact_us/contact.php` |
| Admin login | `/admin_cp/index.php` |
| Admin dashboard | `/admin_cp/dashboard.php` |
| Manage users | `/admin_cp/users.php` |
| Manage categories | `/admin_cp/categories.php` |
| Manage products | `/admin_cp/products.php` |

## Database Schema Notes

The PHP code expects field names such as:

- **Users:** `user_id`, `user_name`, `user_password`, `user_email`, `user_mobile`, `user_location`, `user_image`, `groupID`
- **Categories:** `category_id`, `category_name`, `category_image`
- **Sub-categories:** `sub_category_id`, `sub_category_name`, `category_id`
- **Products:** `product_id`, `product_name`, `product_main_image`, `product_description`, `product_price`, `product_category_id`, `on_sale`, `sale_factor`
- **Orders:** `order_id`, `order_user_id`, `order_total`, `order_location`, `order_mobile`, `order_date`
- **Cart:** `product_id`, `order_id`, `product_name`, `price`, `quantity`, `image`, `sub_total`
- **Comments:** `comment`, `comment_product_id`, `comment_user_id`, `comment_rate`, `comment_date`

Customer registration currently inserts `username`, `email`, and `password` into `users`; the admin module uses different fields such as `user_name` and `user_password`. Ensure the database schema and login flow are consistent before using the project in production.

## Development Notes

- Password values in customer registration and login use `md5()`. MD5 is not suitable for modern password storage; use `password_hash()` and `password_verify()` for a production application.
- Several SQL statements are built directly with user input. Prepared statements and server-side validation should be added before public deployment.
- Session-based authentication is currently used without role-specific middleware.
- Some navigation and page links contain placeholder paths or template names.
- Some cart and checkout code uses fixed example values in a few areas.
- The application has not been provided with a schema migration or seed script.

## Common Setup Issues

### Database connection failed
- Confirm MySQL/MariaDB is running.
- Check both database names and credentials.
- Confirm `mysqli` and `pdo_mysql` are enabled in `php.ini`.
- Import the required tables before opening pages that query the database.

### Login does not work
- Verify that the `users` table and column names match the code.
- Confirm passwords are stored using the same format used by the login page.
- For the admin panel, ensure the account has `groupID = 1`.

### Images or styles do not load
- Verify that the project is hosted under the correct web root.
- Check folder and file-name case; Linux servers are case-sensitive.
- Preserve the existing `css`, `js`, `images`, and `fonts` directories.

## Security Notice

This project is suitable as a learning, demonstration, or development project, but it is not production-ready as-is. Before deployment, review authentication, password hashing, prepared SQL queries, file uploads, sessions, CSRF protection, input validation, error handling, and configuration management.

## License

This project is released under the [MIT License](LICENSE).
