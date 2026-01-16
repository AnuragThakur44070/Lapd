# Laravel API with Docker

A complete RESTful API system with Admin & Seller roles.

## Requirements
- Docker & Docker Compose
- Postman (for testing)

## Setup Instructions

1. **Unzip/Clone** the project.
2. **Build and Run Docker**:
   ```bash
   docker-compose up --build -d
   ```
3. **Install Dependencies & Setup** (Run these commands inside the docker container or via exec):
   ```bash
   # Install PHP dependencies
   docker-compose exec app composer install

   # Generate App Key
   docker-compose exec app php artisan key:generate

   # Run Migrations & Seed (Creates Admin User)
   docker-compose exec app php artisan migrate:fresh --seed

   # Link Storage (for images)
   docker-compose exec app php artisan storage:link
   ```

## Default Credentials
- **Admin**: `admin@gmail.com` / `password`

## API Usage
- Import `postman_collection.json` into Postman.
- Use the `Admin Login` request to get a token.
- Set `admin_token` variable in Postman.
- Use `Create Seller` to create a seller.
- Use `Seller Login` to get a seller token.
- Set `seller_token` variable.
- Test other endpoints.

## Features
- **Authentication**: Laravel Sanctum (Admin/Seller specific guards/middleware).
- **Roles**: Admin can manage sellers. Sellers manage products.
- **Products**: CRUD with multiple Brands and Image Upload.
- **PDF**: Generate Product PDF with total price calculation.
- **Docker**: Nginx + PHP-FPM + MySQL setup.
