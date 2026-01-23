# Getting Started

[Home](Home) · [Modes](Modes) · [Troubleshooting](Troubleshooting)

There are a few ways you can access DSBG-Shuffle.
* Streamlit Cloud: https://dsbg-shuffle.streamlit.app/
  * Settings and saved items (e.g. encounters, campaigns, character builds, etc.) are saved to a hosted database and is based on your device and browser.
* A Streamlit website that runs on your machine (or a Docker container). Once it’s running, you’ll use it from a browser.
  * Settings and saved items are saved to JSON files on your machine/container. Any device that accesses the app in this way will use the same settings.

## Local Option A: Run locally (Python)

**Prereqs**
- Python 3.11+ recommended

**From the repository root:**

```bash
pip install -r requirements.txt
streamlit run app.py
```

Open: http://localhost:8501

Important: the app uses relative paths and expects to run from the **repository root**.

## Local Option B: Run with Docker

Docker runs Streamlit on port **8501** and persists your `data/` in a named Docker volume.

```bash
docker compose up --build
```

Open:
- http://localhost:8501 (same machine)
- http://server-ip:8501 (other devices on your LAN)

### Reset Docker saved data

If you want a clean slate (this removes saved settings/campaigns/encounters stored under `data/`):

```bash
docker compose down
docker volume rm dsbg-shuffle-streamlit_dsbg_data
```

### Windows LAN note

If other devices can’t connect, allow inbound TCP **8501** in Windows Defender Firewall.

## First run checklist

1. Open the sidebar.
2. Enable your **Expansions**.
3. Pick your **Party** (some modes require at least 1 character selected).
4. Pick a **Mode**.
5. Adjust UI options (card width / compact layout) if needed, then click **Save** in the sidebar.

---

Next: [Modes Overview](Modes)
