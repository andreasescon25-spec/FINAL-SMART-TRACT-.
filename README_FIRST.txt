SMART TRACK - READY-TO-RUN LOCAL PROJECT

REQUIREMENTS
- Windows with XAMPP installed
- Apache and MySQL started in XAMPP
- PHP 8.1+ with PDO MySQL enabled

INSTALL
1. Extract the SmartTrack folder.
2. Copy the extracted folder into C:\xampp\htdocs\
   Final path: C:\xampp\htdocs\SmartTrack\
3. Open XAMPP Control Panel and start Apache and MySQL.
4. Open http://localhost/phpmyadmin
5. Select Import and import smart_track.sql.
6. If your MySQL root password is not blank, edit config.php:
   DB_HOST, DB_NAME, DB_USER, DB_PASS.
7. Open http://localhost/SmartTrack/index.html
8. Choose "Create a store account", register your store assistant and store,
   then sign in.

INCLUDED
- Seven HTML pages (login/register, dashboard, cashflow, inventory,
  customer credit, reports, settings)
- Main frontend stylesheet (style.css) and backend status stylesheet (backend.css)
- JavaScript integration (backend.js and script.js) for the supplied pages
- PHP API endpoints for authentication, dashboard, cashflow, inventory,
  customer credit/payments, reports, and store settings
- MySQL schema in smart_track.sql

IMPORTANT SCOPE NOTES
- The current package does not include retail checkout, sale_items, or
  automatic stock deduction after a sale.
- Cashier management, notifications, and backup tabs are display-only.
- Reports summarize cashflow transactions and outstanding customer credit;
  they do not calculate gross sales, COGS, or profit from a sales ledger.
- This package is for local development/demo use, not public production use.
  Add CSRF protection, stricter validation, role permissions, HTTPS, rate
  limiting, and database backups before public deployment.

TROUBLESHOOTING
- Do not open the HTML files by double-clicking; use the localhost URL.
- Confirm Apache and MySQL are running.
- Check config.php if database credentials differ from XAMPP defaults.
- If a table is missing, re-import smart_track.sql into smart_track.
