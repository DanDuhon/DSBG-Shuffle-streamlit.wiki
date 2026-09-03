# Troubleshooting

[Home](Home) · [Getting Started](Getting-Started) · [Modes](Modes) · [Accounts & Saving](Accounts-and-Saving)

## The app runs, but images / encounters / data are missing

Most commonly, this is a working-directory or persistence issue.

### Local run: make sure you ran from the repo root

Run Streamlit from the repository root so relative paths resolve:

```bash
streamlit run app.py
```

### Docker run: understand the `data/` volume

Docker persists `/app/data` in a named volume. On first run, the container seeds that volume.

If your volume is in a bad state (or you want to reset everything), remove it:

```bash
docker compose down
docker volume rm dsbg-shuffle-streamlit_dsbg_data
```

Then start again:

```bash
docker compose up --build
```

## Cloud site: I can’t sign in / my saves are gone

The cloud site moved to **email + password** accounts. Google sign-in and email magic
links no longer exist.

- **You used to sign in with Google or a magic link**: pick **Reset/Migrate** in the
  sidebar and use *the same email address as before*. Submit with the code box blank to
  get an 8-digit code by email, then enter the code plus a new password. Your old data
  is still on that account. Signing up fresh instead gives you an empty account.
- **"Account created. Check your email to confirm it, then log in."**: the sign-up
  worked, but the account needs email confirmation before it will issue a session.
- **You get logged out unexpectedly**: the session cookie lasts 30 days per browser.
  Clearing cookies, private/incognito windows, and switching browsers all drop it.
- **Nothing you change is being saved**: you’re logged out. Logged-out changes apply to
  the current session only. Log in, then re-apply and **Save**.
- **No account controls in the sidebar at all**: that’s a self-hosted run (or a
  deployment without Supabase configured). Self-hosted runs have no login and save to
  disk — see [Accounts & Saving](Accounts-and-Saving).

## `pip install -r requirements.txt` fails

`requirements.txt` is fully pinned for **CPython 3.14**. On an older Python, pip can’t
find matching wheels and either errors out or tries to build from source. Check your
version with `python --version` (or `python3 --version`) and install 3.14.

## I can’t access it from another device on my LAN (Windows)

- Confirm you’re using `http://<your-lan-ip>:8501`.
- Allow inbound TCP **8501** in Windows Defender Firewall.
- Verify the machine running the app and the device are on the same network.

## The UI feels cramped on mobile

- In the sidebar, enable **Compact layout**.
- Increase **card width** until cards are readable.

## I changed sidebar settings but they didn’t “stick”

The sidebar uses a draft/save flow.

- After changing settings, click **Save** in the sidebar.
- If you’re using Docker, confirm you didn’t delete the Docker volume (that would reset settings).

## I want to fully reset the app state

- Local run: restart Streamlit (stop the process and run again).
- Docker run: restart the container (`docker compose restart`).
- For a full data reset in Docker, remove the `dsbg_data` volume (see above).

---

Back: [Home](Home)
