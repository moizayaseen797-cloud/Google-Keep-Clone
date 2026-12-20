# Keep Notes - Google Keep Clone (Web Technologies Project)

A notes application inspired by Google Keep, built with **HTML5, CSS3, JavaScript, PHP and MySQL**.
It runs locally on **XAMPP (Windows)**. No frameworks, no Node.js, no internet connection needed.

* Database name: **`keep_notes_db`**
* Default URL: **http://localhost/google-keep-clone/**
* 50 screens (see `PAGE-MAP.md`), plus two extra features: **High-Priority Notes** and **Focus Mode**

---

## 1. Installation (step by step)

1. **Extract** `Google_Keep_Clone_Complete.zip`. You will get a folder named `google-keep-clone`.
2. **Copy** the whole `google-keep-clone` folder into `C:\xampp\htdocs\`.
   The result must be `C:\xampp\htdocs\google-keep-clone\index.php`
   (not `...\google-keep-clone\google-keep-clone\index.php` - check this if you get "Not Found").
3. Open the **XAMPP Control Panel** and click **Start** next to **Apache** and **MySQL**. Both should turn green.
4. Open **phpMyAdmin**: go to http://localhost/phpmyadmin/ in your browser.
5. **Import the database** (no need to create tables by hand):
   1. Click the **Import** tab at the top.
   2. Click **Choose File** and select `database.sql` from the project folder.
   3. Scroll down and click **Import** (or **Go**).
   4. You should see a green success message and a new database called `keep_notes_db` on the left, containing 9 tables.

   *Alternative:* click **New**, create a database named `keep_notes_db` (collation `utf8mb4_unicode_ci`), select it, then use Import on it with the same file.
6. **Database credentials (only if needed):** the project uses the XAMPP defaults - user `root`, **empty password**, host `localhost`, database `keep_notes_db`.
   If your MySQL has a different password, open `config/config.php` in a text editor and change `DB_USER` / `DB_PASS`.
7. **Check the setup (optional but recommended):** open http://localhost/google-keep-clone/check.php - every line should have a green tick.
8. **Open the app:** http://localhost/google-keep-clone/
9. Click **Sign up**, create an account, log in, and start using it. On an empty account press **Load sample notes** to see example data.

---

## 2. Main features

* **Accounts:** welcome, sign up, log in, log out, forgot password, profile (PHP sessions, `password_hash`).
* **Notes:** create, edit, details, colors (10), pin, favorite, archive, trash, restore, delete forever, grid/list view, search (title, text, checklist items), recently updated.
* **Organization:** labels (create, edit, assign, view by label), categories Study / Personal / Work.
* **Checklists:** create, edit, add/tick/remove items, completed and in-progress lists.
* **Reminders:** set date + time, upcoming, past-due, details, mark done, reschedule, remove.
* **High-Priority Notes:** mark/unmark, own dashboard, badge, details page, search, filter by label, empty screen. Stored in MySQL.
* **Focus Mode:** 15/25/45/60 min or custom, subject or note, start/pause/resume/reset/cancel, completion screen, counters, history stored in MySQL.
* **Settings:** light/dark theme, default view, default note color, JSON/CSV export, help and shortcuts, about page.
* **Keyboard shortcuts:** `c` new note, `l` new checklist, `/` search, `g` home, `f` focus, `?` help.

### Forgot-password limitation (important)
XAMPP cannot send e-mail without extra configuration, so **this project never sends e-mail**.
In local demo mode (`SHOW_RESET_LINK` = `true` in `config/config.php`) the page shows the reset link on screen and says clearly that no e-mail was sent.
On a real website you would set it to `false` and e-mail the link instead.

---

## 3. Project structure

```
google-keep-clone/
  index.php  login.php  register.php  logout.php  dashboard.php  forgot-password.php  reset-password.php  check.php
  config/config.php        <- database name, user, password
  includes/                <- shared header, sidebar, footer, database + helper code
  assets/css  assets/js  assets/images
  notes/  labels/  archive/  trash/  checklists/  reminders/  priority/  focus/  settings/  profile/
  database.sql   README.md   PAGE-MAP.md   TESTING.md
```

How the code is organised (useful when your teacher asks you to explain it):
* Every page starts with `includes/bootstrap.php`, which loads the database connection (`db.php`), helper functions (`functions.php`), note functions (`notes_lib.php`) and the note card drawing code (`note_card.php`).
* `header.php`, `sidebar.php` and `footer.php` are included by every page so the design stays the same.
* Buttons that change data (pin, archive, delete ...) are small HTML forms that POST to an `actions.php` file, which checks the CSRF token and the owner of the note, changes the database and redirects back.

## 4. Security measures

* Passwords: `password_hash()` / `password_verify()`.
* Every SQL query uses PDO **prepared statements**.
* Sessions for login; private pages call `require_login()`; every note/label/reminder query includes the logged-in `user_id`, so users can only reach their own data.
* **CSRF tokens** on every form that changes data (including logout and downloads).
* All output goes through `h()` (`htmlspecialchars`) to prevent XSS.
* Server-side validation of all input; redirects after actions are limited to pages inside this project.
* Database password is never shown in the interface. (`APP_DEBUG` in `config.php` shows technical error text - set it to `false` on a real server.)

---

## 5. Troubleshooting

| Problem | What to do |
|---------|-----------|
| **Apache will not start (port 80 in use)** | Skype, IIS or another web server may use port 80. Close it, or in XAMPP click Config > Service and Port Settings and change Apache's port (e.g. 8080). Then open `http://localhost:8080/google-keep-clone/`. |
| **MySQL will not start (port 3306 in use)** | Another MySQL service is running. Stop it in Windows Services, or change the MySQL port in XAMPP and set `DB_PORT` in `config/config.php`. |
| **"Cannot connect to the database"** | Start MySQL in XAMPP. Check `config/config.php` (user `root`, empty password by default). Open `check.php` to see MySQL's exact message. |
| **"Unknown database keep_notes_db"** | You have not imported `database.sql` yet (step 5), or you imported into a differently named database. |
| **"Access denied for user root"** | You set a MySQL root password. Put it in `DB_PASS` in `config/config.php`. |
| **Page shows "Not Found" / 404** | The folder is in the wrong place. The file must be `C:\xampp\htdocs\google-keep-clone\index.php`. |
| **Links or CSS are broken** | Do not put spaces in the folder name. If it still fails, set `BASE_URL_OVERRIDE` in `config/config.php` to `'/your-folder-name'`. |
| **"could not find driver"** | Open `C:\xampp\php\php.ini`, make sure the line `extension=pdo_mysql` has no `;` in front, then restart Apache. |
| **Blank white page** | Open `C:\xampp\apache\logs\error.log`. Check that you are using a current XAMPP (PHP 7.4 or newer). |
| **"Missing file" / include errors** | The ZIP was not fully extracted or a folder was moved. Re-extract the ZIP and copy the complete folder again. |
| **"Security check failed"** | Your form expired or cookies are blocked. Go back, refresh the page and try again. |
| **Wrong times on reminders** | Change `APP_TIMEZONE` in `config/config.php` (default `Asia/Karachi`). |

Requirements: XAMPP with PHP 7.4 or newer (tested design target: PHP 8.x) and MySQL/MariaDB.

---

## 6. Honest testing note

See `TESTING.md`. The project was checked with automatic static checks (bracket balance, includes, link targets, SQL placeholder counts, JavaScript syntax). It could **not** be run on a live XAMPP/MySQL server while it was built, so please follow the manual test checklist in `TESTING.md` once on your own computer.
