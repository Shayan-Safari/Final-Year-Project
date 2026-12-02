# Headline Hub: News & Weather Website

A responsive news and weather website with user accounts, an admin area and live weather data. I built it as my final-year project for my BSc (Hons) Computer Science at the University of Hertfordshire.

**Built with:** PHP · MySQL · JavaScript · jQuery · HTML5 · CSS3 · OpenWeatherMap API · Leaflet · FlexSlider

---

## Features

**News**
- Homepage with a sliding carousel of headline stories (FlexSlider)
- Further news pages with image-led article layouts
- Logged-in users can save stories to their favourites

**Live weather**
- Real-time weather for major cities from the OpenWeatherMap API
- Interactive map (Leaflet + OpenStreetMap): click a city marker to see its current conditions
- Weather backgrounds that change with conditions (sunny, rainy, snowy, misty and more)

**User accounts**
- Registration with checks for matching passwords and duplicate usernames or emails
- Login and logout with PHP sessions
- A personal user dashboard

**Admin area**
- Separate admin login and dashboard
- Admin view of all registered users

**Security basics**
- Passwords are hashed before they're stored, never saved as plain text
- All database queries use prepared statements, which protects against SQL injection
- Dashboard pages redirect visitors who aren't logged in

**Also included:** a contact form, newsletter sign-up form and social media links in every page footer.

## Project structure

| File | What it does |
|---|---|
| `homepage.html`, `page2.html` | News pages with the carousel and articles |
| `weather.html`, `weather.js`, `weather1.js` | Weather page, live API data and interactive map |
| `contactus.html` | Contact form |
| `userlogin.html`, `user_action.php` | User registration and login |
| `adminpage.html`, `login_db.php` | Admin login |
| `user_dashboard.php`, `admin_dashboard.php` | Dashboards for users and admins |
| `view_users.php` | Admin list of registered users |
| `save_favorite.php` | Saves a news story to a user's favourites |
| `logout.php` | Ends the session and redirects |
| `db_connect.php` | Database connection |
| `styles.css` | Site-wide styling |

## Running it locally

1. **Install XAMPP** (or WAMP/MAMP) and start **Apache** and **MySQL**.
2. **Copy the project** into the `htdocs` folder (for XAMPP).
3. **Create the database** in phpMyAdmin, named `headline_hub_db`, with these tables:

   ```sql
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(50) NOT NULL UNIQUE,
     email VARCHAR(100) NOT NULL UNIQUE,
     password VARCHAR(255) NOT NULL
   );

   CREATE TABLE admin (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(50) NOT NULL UNIQUE,
     password VARCHAR(255) NOT NULL
   );

   CREATE TABLE favorites (
     id INT AUTO_INCREMENT PRIMARY KEY,
     user_id INT NOT NULL,
     news_id INT NOT NULL,
     FOREIGN KEY (user_id) REFERENCES users(id)
   );
   ```

4. **Add your own OpenWeatherMap API key** (free at [openweathermap.org](https://openweathermap.org/api)) in `weather.js`, `weather1.js` and `script.js`.
5. **Open** `http://localhost/Final-Year-Project/homepage.html` in your browser.

## What I learned

- How a front end, a PHP back end and a MySQL database work together, from a form being submitted to a row being saved
- Managing logins with sessions, and keeping pages private to logged-in users
- Writing safer database code with prepared statements
- Working with a third-party API and handling the data it sends back
- Organising a multi-page site so it stays consistent and easy to navigate

## Next steps

Improvements I'd make with more time:

- **Stronger password hashing:** switch from SHA-256 to PHP's built-in `password_hash()` (bcrypt), which adds a unique salt to every password
- **Clearer roles:** store a separate role for admins and users in the session, so each dashboard checks the right permission
- **Admin news management:** finish the add, edit and delete news pages linked from the admin dashboard
- **Safer output:** escape user data on every page with `htmlspecialchars()`
- **Configuration:** move the API key and database details into a config file kept out of version control
- **Working forms:** connect the contact and newsletter forms to the back end

---

**Author:** Shayan Safarinejad · [LinkedIn](https://www.linkedin.com/in/shayan-safarinejad/) · [GitHub](https://github.com/Shayan-Safari)
