
# E-Rent – Property Rental Management Platform

<p align="center">
  <img src="public/images/landing.png" alt="E-Rent Banner" width="100%">
</p>
A web application for listing and managing rental properties, designed to simplify property rentals and accommodation management. This academic project was developed in 2025.

The application was built using Laravel and Bootstrap 5, with features for property listings, rental bookings, and property management.

## Technology Stack

| Technology | Purpose |
|---|---|
| Laravel 12 | Backend Framework |
| PHP 8.3 | Programming Language |
| Bootstrap 5 | Frontend Framework |
| MySQL | Database Management |
| JavaScript | Frontend Functionality |

## Features

- Public property listings
- Property search and browsing
- Rental booking management
- Property management
- Host account application
- Host dashboard for host operations
- Admin dashboard for overall operations

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- PHP
- Composer
- MySQL

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/rtch-cntlls/Property-Rental-Management-Platform.git
```

**2. Navigate to the project directory**

```bash
cd Property-Rental-Management-Platform
```

**3. Install PHP dependencies**

```bash
composer install
```

**4. Create the environment file**

```bash
cp .env.example .env
```

**5. Generate the application key**

```bash
php artisan key:generate
```

**6. Configure the database**

Update the database settings in your `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

**7. Run database migrations**

```bash
php artisan migrate
```

**8. Start the development server**

```bash
php artisan serve
```

Open the application at `http://127.0.0.1:8000`.

## Project Information

| Detail | Description |
|---|---|
| Project Type | Academic Project / Open Source |
| Project Category | Web Application |
| Application | Property Rental Management Platform |
| Developed | 2025 |
| Academic Level | junior (3rd year) |
| Platform | Web |

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a pull request.
