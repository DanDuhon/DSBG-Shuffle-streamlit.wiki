# Accounts & Saving

[Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)

Where your settings and saved items live depends on how you run the app.

| How you run it | Login? | Where data is saved |
| --- | --- | --- |
| [Streamlit Cloud](https://dsbg-shuffle.streamlit.app/) | Yes — email + password | A hosted database, tied to **your account** |
| Local (Python) | No | JSON files under `data/` on your machine |
| Docker | No | JSON files in the `dsbg_data` Docker volume |

Self-hosted runs have no login at all, so anyone who can reach the app shares the
same saved data.

## Signing in on the cloud site

The cloud site uses **Supabase email + password** accounts. The account controls are
at the top of the sidebar, with three actions: **Log In**, **Sign Up**, and
**Reset/Migrate**.

> Google sign-in and email magic links have been removed. If you used either one,
> go to [Migrating from Google or magic-link](#migrating-from-google-or-magic-link).

### Sign Up

1. Pick **Sign Up**.
2. Enter an email and a password, then **Submit**.

If the account is created but no session comes back, you'll be told to confirm the
address from your email first, then log in.

### Log In

1. Pick **Log In**.
2. Enter your email and password, then **Submit**.

Your session is kept in a browser cookie that lasts **30 days**, so you normally stay
logged in between visits on that browser. The login is refreshed automatically while
you use the app, so long sessions won't drop you.

**Log Out** only signs out the device you clicked it on. Your phone stays logged in
when you log out on your laptop.

### Reset/Migrate (forgotten password, or a legacy account)

The same form handles both.

1. Pick **Reset/Migrate**.
2. Enter your email, leave the code box **blank**, and **Submit**. You'll get an email
   with an **8-digit code**.
3. Enter that code plus a new password, then **Submit**. You're logged in right away.

### Migrating from Google or magic-link

If you used to sign in with Google or an email magic link, use **Reset/Migrate** with
**the same email address you used before**. The new password attaches to your existing
account, so your settings, saved encounters, campaigns, and character builds all come
with you.

Don't use **Sign Up** for this — a different address (or a fresh account) starts empty.

## What saving requires

- **Logged in**: settings, saved encounters, campaigns, and character builds are
  written to your account and follow you to any browser or device you log in from.
- **Logged out**: changes still apply to the session you're looking at, but nothing is
  saved. Reload the page and they're gone.

Remember that the sidebar uses a draft/save flow — after changing sidebar settings,
click **Save**.

## Self-hosting with accounts

The account UI appears only when the deployment is configured as cloud **and** Supabase
credentials are present. In Streamlit secrets (or environment variables):

- `DSBG_DEPLOYMENT = "cloud"`
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`

Without all three, the app skips auth and persists to disk.

---

Related: [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting)
