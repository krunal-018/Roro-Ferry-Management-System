<div align="center">

# 🚢 Ro-Ro Ferry Management System

**Online ticket booking and full administration for a Roll-on/Roll-off ferry service.**

[![Live demo](https://img.shields.io/badge/Live-Open_the_demo-3b82f6?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b0d12)](https://roro-ferry.freedev.app/Roro-Ferry-Management-System-main/Roro-Ferry-Management-System-main/index.php)
[![PHP](https://img.shields.io/badge/PHP-8-3b82f6?style=for-the-badge&logo=php&logoColor=white&labelColor=0b0d12)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-3b82f6?style=for-the-badge&logo=mysql&logoColor=white&labelColor=0b0d12)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-3b82f6?style=for-the-badge&logo=bootstrap&logoColor=white&labelColor=0b0d12)](https://getbootstrap.com/)
[![Docker](https://img.shields.io/badge/Docker-Render-3b82f6?style=for-the-badge&logo=docker&logoColor=white&labelColor=0b0d12)](Dockerfile)

### [▶ Open the live demo](https://roro-ferry.freedev.app/Roro-Ferry-Management-System-main/Roro-Ferry-Management-System-main/index.php)

*Checkout is disabled in the public demo.*

</div>

---

## Overview

A web-based **Ro-Ro (Roll-on/Roll-off) ferry ticket booking and management system** built with PHP, MySQL, Bootstrap 5 and JavaScript. Passengers can search trips, pick seats, add onboard packages and download a PDF ticket. Administrators manage trips, bookings, facilities and site content from a dedicated admin panel.

Built during the B.Sc. IT programme at VNSGU, Surat (Jan – Apr 2025). The project report is in [`docs/`](docs/).

## Features

<table>
<tr>
<td valign="top" width="50%">

### 👤 Passenger site
- **Accounts** – registration, login and profile image, with email verification
- **Trip search** – availability, schedules and fares
- **Seat selection** – interactive seat map
- **Packages & facilities** – cabins, hotel, gym, pool, club, cinema hall and game zone
- **PDF tickets** – generated with a QR code after booking
- **Contact form** – with automatic admin notification
- **Checkout** – legacy Cashfree sandbox integration, off by default

</td>
<td valign="top" width="50%">

### 🔑 Admin panel
- **Dashboard** – bookings, revenue, active trips and open queries
- **Trips & schedules** – create, edit and remove trips, routes and fares
- **Bookings** – passenger lists, cancellations and refunds
- **Amenities** – facilities, features and travel packages
- **User queries** – read and answer contact messages
- **Site content** – homepage carousel, team section and contact details

</td>
</tr>
</table>

## Technology stack

| Layer | Technologies |
| --- | --- |
| **Backend** | PHP 8 (object-oriented and procedural) |
| **Database** | MySQL – schema and seed data in [`roroferry.sql`](roroferry.sql) |
| **Frontend** | HTML5, CSS3, JavaScript (ES6+), jQuery, Bootstrap 5, Bootstrap Icons, Swiper JS |
| **Libraries (Composer)** | `phpmailer/phpmailer` (email), `dompdf/dompdf` (PDF tickets), `endroid/qr-code` (QR codes), `cashfree/cashfree-pg` (payments) |
| **Deployment** | [`Dockerfile`](Dockerfile) on `php:8.3-apache` and a [`render.yaml`](render.yaml) Blueprint |

## Getting started

### 1. Prerequisites
- A local server stack with **PHP 8.0+** and **MySQL**, such as [XAMPP](https://www.apachefriends.org/), WampServer or Laragon
- [Composer](https://getcomposer.org/)

### 2. Clone into your web root
```bash
cd C:/xampp/htdocs
git clone https://github.com/krunal-018/Roro-Ferry-Management-System.git
cd Roro-Ferry-Management-System
composer install
```

### 3. Create the database
Create an empty MySQL database named `roroferry` and import [`roroferry.sql`](roroferry.sql). The seed contains catalogue, trip and seat data. It does **not** include user accounts, administrator credentials or booking history, so create an admin account in your local database yourself.

### 4. Configure environment variables
Set these in the Apache or PHP environment:

| Purpose | Variables |
| --- | --- |
| Database | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` |
| Email | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_FROM`, `SMTP_FROM_NAME` |

Then open `http://localhost/Roro-Ferry-Management-System/`.

### Run with Docker
```bash
docker build -t roro-ferry .
docker run -p 8080:80 -e DB_HOST=... -e DB_NAME=roroferry -e DB_USER=... -e DB_PASSWORD=... roro-ferry
```

## Security notes

- Checkout and the legacy payment callback routes are **disabled by default**. Keep `ENABLE_LEGACY_SANDBOX_CHECKOUT` unset on public hosts.
- The legacy checkout is only for isolated local sandbox testing, with `CASHFREE_APP_ID` and `CASHFREE_SECRET_KEY` from a test account.
- The Docker image blocks web access to config folders, `.sql`/`.md`/`.yaml` files and PHP execution in upload folders.
- Credentials that appeared in earlier commits should be rotated before reuse. Old commits can still contain the original data.

## Project structure

```
Roro-Ferry-Management-System/
├── admin/            # Admin panel pages
│   ├── ajax/         # AJAX handlers for trips, packages, contacts, team, carousel
│   ├── css/  inc/    # Admin styles and shared header / scripts
│   └── uploads/      # Carousel, package and facility images
├── ajax/             # Login, registration and seating endpoints
├── css/  images/     # Site styles and static images
├── docs/             # Project report and documentation
├── inc/              # DB connection, SMTP config, header and footer
├── uploads/          # User profile pictures
├── roroferry.sql     # Database schema and seed data
├── Dockerfile        # PHP 8.3 + Apache image
├── render.yaml       # Render deployment
└── *.php             # Passenger pages: index, trip, seat_selection, booking, summary …
```

---

<div align="center">

Built by **Krunal Kaklotar** · B.Sc. Information Technology, VNSGU Surat

[Live demo](https://roro-ferry.freedev.app/Roro-Ferry-Management-System-main/Roro-Ferry-Management-System-main/index.php) · [Portfolio](https://krunal-018.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/krunal-kaklotar/) · [GitHub](https://github.com/krunal-018)

</div>
