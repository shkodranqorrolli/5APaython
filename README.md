# Festival Tickets – PHP/MySQL

Web-aplikacion për rezervimin e biletave të festivaleve në Kosovë. Klienti nuk krijon account; zgjedh festivalin dhe plotëson formularin. Administratori menaxhon rezervimet dhe festivalet.

## Teknologjitë
PHP 8+, MySQL/MariaDB, PDO, HTML5, CSS3, JavaScript minimal, XAMPP.

## Instalimi në XAMPP
1. Starto **Apache** dhe **MySQL** në XAMPP.
2. Kopjo folderin `festival-tickets` në:
   `C:\xampp\htdocs\festival-tickets`
3. Hape `http://localhost/phpmyadmin`
4. Zgjidh **Import** dhe importo `database/festival_tickets.sql`.
5. Nëse MySQL ka password tjetër, ndrysho `config/database.php`.
6. Hape `http://localhost/festival-tickets/`

## Admin
URL: `http://localhost/festival-tickets/admin/login.php`

Username: `admin`  
Password: `Admin123!`

Për përdorim real në server, ndrysho password-in dhe konfigurimin e databazës.

## Database
Emri: `festival_tickets`

Tabelat:
- `festivals`
- `reservations`
- `admins`

`reservations.festival_id` lidhet me `festivals.id`.

## Funksionet
- Homepage me festivalet
- Rezervim pa register/login
- Validim të formularit
- Faqe konfirmimi me ID të rezervimit
- Admin login me `password_hash()` / `password_verify()`
- Dashboard me statistika
- Kërkim dhe filtrim rezervimesh
- Ndryshim statusi: Në pritje, Pranuar, Anuluar, Në përpunim
- Shtim dhe aktivizim/çaktivizim festivalesh
- PDO prepared statements
- Responsive design

## Imazhet
Folderi `assets/images/` përmban imazhe placeholder SVG:
- `sunnyhill.svg`
- `dokufest.svg`
- `beerfest.svg`

Mund t'i zëvendësosh me fotografi reale duke ndryshuar edhe emrin e file-it në databazë nëse është e nevojshme.

## Rrjedha
Homepage → Festival → Rezervo Biletë → Formulari → Validation → MySQL → Statusi "Në pritje" → Success.

## Shënim
Sistemi është për rezervime dhe nuk proceson pagesa online ose bileta zyrtare të festivaleve.
