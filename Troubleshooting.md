# Troubleshooting

[Home](Home) · [Getting Started](Getting-Started) · [Modes](Modes)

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
