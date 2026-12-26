# Giftable 🎁

Our family's wish lists, for birthdays and holidays all year.

- Everyone logs in with their name and a password before they can see any list.
- Fill in your own list, or pick a person and tap **I'll get this** so nobody buys
  the same gift twice. People who only shop, like grandparents, get a login too.
- Nobody sees what's been claimed on their own list, before or after the big day.
  That includes the parent dashboard and its spreadsheet.
- Works on any phone or computer, and can be added to the home screen like an app.

Categories: Beauty & body, Books, Games, Clothing, Shoes, Essentials (underwear,
socks, hats, gloves, winter coats), Favorite snacks, Favorite drinks, Home
appliances, Decorations, Charities. Each person also has favorite colors and sizes.
Every gift can have a link, price, priority, size and color (clothing, shoes and
essentials), and notes.

## How it's built

A plain website (no build step) hosted on GitHub Pages, with a free Supabase
database so everyone sees the same lists.

| File | What it is |
| --- | --- |
| `index.html`, `styles.css`, `app.js` | The app |
| `config.js` | Where the Supabase URL and key go |
| `supabase/setup.sql` | Creates the database tables and the four kids |
| `manifest.webmanifest`, `sw.js`, `icons/` | Home-screen app support |

| `supabase/functions/giftable-preview/` | The link auto-fill helper (a Supabase Edge Function) |
| `.github/workflows/keep-awake.yml` | Visits the database weekly so the free plan doesn't pause it |

## Setup

### 1. Database (Supabase)

1. In your Supabase project, open **SQL Editor**, paste all of `supabase/setup.sql`, and run it.
2. Open **Project Settings → API** and copy the **Project URL** and the
   **publishable / anon key** into `config.js`.

### 2. Website (GitHub Pages)

1. Create a new repository on GitHub, for example `giftable`.
2. Upload every file in this folder (keep the `icons` and `supabase` folders).
3. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**,
   pick `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/giftable/`.

### 3. Passwords and sharing

Everyone logs in with their **name and password**. The database refuses to send any
list without a valid login.

- Send **everyone** the family link: `https://jack-norby.github.io/giftable/`
- They pick their name and type their password. The device stays logged in.
- Capital letters don't matter. 5 wrong tries locks that name for 15 minutes.
- After logging in they can tap **Change password**, and **Log out** on a shared computer.
- Parents reset passwords and add people from the **parent dashboard**.

If the dashboard isn't an option, reset a password by running this in the Supabase SQL Editor
(change the name and type the new password in lowercase):

```sql
update giftable_secrets
   set pin_hash = crypt('newpassword', gen_salt('bf')), failed_attempts = 0, locked_until = null
 where person_id = (select id from giftable_people where slug = 'jack');
```

### Add to home screen

- **iPhone:** open the link in Safari → Share → **Add to Home Screen**.
- **Android:** open the link in Chrome → ⋮ menu → **Add to Home screen**.

On iPhone the home-screen app keeps its own login, so log in once more
after adding it.

## Features

- **My shopping list** with *Mark as bought* and a running total, on any device
  you log in to.
- **Protected claims.** If a kid deletes or edits a gift someone claimed, the
  claimer is warned instead of the gift silently vanishing.
- **✨ New badges** for gifts added or put on sale since your last visit.
- **⭐ Top picks.** Each person can star up to 3 gifts; they show first.
- **Photos and auto-fill.** Paste a store link and tap ✨ Fill in. Some stores
  (Amazon, for example) block this, so the details are typed in by hand.
- **Sale prices** and a **price filter**.
- **Countdown** to whichever comes next: a family birthday, Valentine's Day,
  Mother's Day, Father's Day or Christmas. Birthdays are in `BIRTHDAYS` in `app.js`.
- **Themes** follow the countdown: birthday, Valentine's Day, Mother's Day,
  Father's Day and Christmas. Add `?date=2027-02-10` to the address to preview any day.
- **Parent dashboard** (link at the bottom of the family page): progress and
  spending per kid, who's shopping, reset passwords, add people, and a
  spreadsheet backup. The parent password is set in the SQL Editor (see
  `supabase/setup.sql`) and can be changed from the dashboard.

### Auto-fill helper

Deploy `supabase/functions/giftable-preview/index.ts` as an Edge Function named
`giftable-preview` with **Verify JWT turned off**.

## Good to know

- Claims on your own list are never sent to you, on any device, because the
  database leaves them out for whoever is logged in.
- Only the person who claimed a gift can undo the claim.
- To add another person (a spouse, a new grandkid), run in the SQL Editor:

  ```sql
  insert into giftable_people (slug, name, sort) values ('sam', 'Sam', 5);
  insert into giftable_secrets (person_id, pin_hash)
  select id, crypt('sam', gen_salt('bf')) from giftable_people where slug = 'sam';
  ```
