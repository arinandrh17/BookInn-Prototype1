# BookInn
Local PHP/MySQL MVP based on EABMS wireframes. Requires PHP 8.1+ with pdo_mysql and MySQL/MariaDB.

1. Extract BookInn into C:\laragon\www\BookInn.
2. Start Apache and MySQL in Laragon.
3. Import schema.sql using phpMyAdmin or HeidiSQL into a fresh database.
4. Edit config.php if your database credentials differ.
5. Open http://localhost/BookInn/ . Demo users are created on first visit.

Demo IDs: S10234 (staff), A100 (admin), X100 (super admin). All use BookInn123! . Change credentials before any shared use.

Payment and refund records are simulations, not actual transactions. Expiry runs when the application receives a request. Checkout and block end dates are exclusive. Paid changes retain original price and duration. CSV opens in Excel; browser printing can save PDF. No external email, gateway, payroll integration, photo uploads, editable permissions, partial unblock, or advanced report filters. The UI is an adaptation, not pixel-identical. Production deployment requires security review, HTTPS, rate limiting, private database configuration, backup and real integrations. PHP syntax checked; database integration not tested in the authoring environment (pdo_mysql unavailable).
