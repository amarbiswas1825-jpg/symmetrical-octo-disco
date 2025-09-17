Raja Luck — Demo Project
========================

Files included:
- index.html         (Frontend page)
- channels.json      (Channel list used by frontend)
- admin.php          (Simple file-based admin to add/edit/delete channels)
- apply.php          (Receives APPLY submissions and logs them to applies.log)
- applies.log        (created after first apply request)
- db.sql             (optional SQL for MySQL approach)
- README.txt         (this file)

How to use:
1. Upload all files to a PHP-compatible hosting folder (e.g., public_html).
2. Make sure channels.json is writable by the server (chmod 664 or 666 if needed).
3. Open admin.php in browser to add/edit/delete channels. (Important: Protect admin.php with a password for production.)
4. Open index.html — it will fetch channels.json and show JOIN buttons and APPLY behaviour.
5. When user clicks JOIN CHANNEL it opens the channel link in a new tab and marks it joined.
6. APPLY button works only after all channels are joined and UPI ID entered; it then shows:
   "WITHDRAWAL successful! Please Wait 2/3 hours"
7. apply.php will log submissions to applies.log (if your host supports writing files).

Security notes:
- This repo is a simple demo for educational purposes. Don't use as-is in production. Add authentication to admin.php and sanitize inputs further.
- For more robust storage, use a database (MySQL) and implement secured admin login.

You can upload this folder to any cheap PHP host (InfinityFree, 000webhost, etc.) or use local testing with XAMPP / MAMP.
