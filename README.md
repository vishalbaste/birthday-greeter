# Birthday Greeter

A PHP cron job that syncs your Google Contacts and sends birthday wishes automatically, so no birthday slips through.

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Google People API](https://img.shields.io/badge/Google_People_API-OAuth_2.0-4285F4?logo=google&logoColor=white)
![Status](https://img.shields.io/badge/status-work_in_progress-orange)

## How it works

1. **Authorize once.** `index.php` runs the Google OAuth 2.0 flow (offline access, `contacts.readonly` scope). The access and refresh tokens are saved locally in `token/credentials.json`, which is git-ignored.
2. **Sync contacts.** `index.php` reads all your connections through the Google People API (paginated, 200 per page) and saves name, phone numbers, emails and birthday in MySQL (`tbl_contacts`). It creates the table on the first run.
3. **Wish daily.** A daily cron runs `wiser.php`. It selects contacts whose birthday is today, works out their age and hands each one to the message sender (email, SMS, WhatsApp, Telegram). The sender class is still in progress; see the roadmap.

Access tokens refresh automatically with the stored refresh token, so the cron runs unattended.

## Tech

- PHP with PDO (prepared statements)
- MySQL
- Google API PHP Client and the People API
- PHPMailer for email delivery
- Composer for dependencies

## Setup

```bash
git clone https://github.com/vishalbaste/birthday-greeter.git
cd birthday-greeter
composer install
cp token/credentials.example.json token/credentials.json
```

1. In Google Cloud Console, create an OAuth client (Web application), enable the **People API**, and add your `token/token-auth.php` URL as a redirect URI.
2. Put the client ID and secret into `token/credentials.json`. **Never commit this file.**
3. Set the database and mail settings as environment variables:

   | Variable | Example |
   |---|---|
   | `DB_HOST` | `127.0.0.1` |
   | `DB_NAME` | `birthdaygreeter` |
   | `DB_USER` | `root` |
   | `DB_PASS` | your MySQL password |
   | `SMTP_USER` | your Gmail address |
   | `SMTP_PASS` | a Gmail **App Password** |

4. Open `index.php` in the browser, click **Google Auth**, and allow access.
5. Schedule the daily job:

   ```cron
   0 7 * * * php /path/to/birthday-greeter/wiser.php
   ```

## Roadmap

- [x] Google OAuth 2.0 with automatic token refresh
- [x] Contact and birthday sync into MySQL
- [x] Daily birthday lookup with age
- [ ] Message delivery class (`classes/brodcast.class.php`): email first, then SMS, WhatsApp and Telegram
- [ ] Bulk insert with bound parameters
- [ ] Personalized message templates
