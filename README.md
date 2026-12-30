# E-Rent — Property Rental Management Platform

E-Rent is a web application for listing and managing rental properties. It allows guests to browse available properties, make rental bookings, and manage their stays, while hosts can manage their properties and reservations.

## 📌 Project Information

| **Detail** | **Description** |
|---|---|
| Project Category | Full-Stack Web Application |
| Application | Property Rental Management Platform |
| Developed | 2025 |
| Platform | Web Application |

## Features

- **Property Listings** – Display and manage available rental properties.
- **Property Search** – Browse and search for available accommodations.
- **Rental Bookings** – Manage guest reservations and booking details.
- **Property Management** – Allow hosts to add, update, and manage their properties.
- **Host Applications** – Allow users to apply for a host account.
- **Host Dashboard** – Manage properties and rental operations.
- **Admin Dashboard** – Manage users, host applications, and platform operations.

## Technology Stack

| Technology | Purpose |
|---|---|
| ![Laravel](https://img.shields.io/badge/Laravel-F53003?style=flat&logo=laravel&logoColor=white) | Backend framework |
| ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white) | Programming language |
| ![Blade](https://img.shields.io/badge/Blade-FF2D20?style=flat&logo=laravel&logoColor=white) | Templating engine |
| ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat&logo=bootstrap&logoColor=white) | UI components and layout |
| ![Bootstrap Icons](https://img.shields.io/badge/Bootstrap_Icons-7952B3?style=flat&logo=bootstrap&logoColor=white) | Interface icons |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white) | Custom styling |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) | Frontend functionality |
| ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chart.js&logoColor=white) | Charts and data visualization |
| ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) | Database management |

## Getting Started

Follow these steps to set up and run E-Rent on your local machine.

### Prerequisites

Make sure you have the following installed:

- [PHP](https://www.php.net/) 8.3 or later
- [Composer](https://getcomposer.org/)
- [MySQL](https://www.mysql.com/)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/rtch-cntlls/e-rent.git
   ```

2. Navigate to the project folder:

   ```bash
   cd e-rent
   ```

3. Install PHP dependencies:

   ```bash
   composer install
   ```

4. Create the environment file:

   ```bash
   cp .env.example .env
   ```

5. Generate the application key:

   ```bash
   php artisan key:generate
   ```

6. Create a MySQL database and update your `.env` file:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=your_database
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

7. Run database migrations:

   ```bash
   php artisan migrate
   ```

8. Start the development server:

   ```bash
   php artisan serve
   ```

9. Open the application in your browser:

   [http://127.0.0.1:8000](http://127.0.0.1:8000)
