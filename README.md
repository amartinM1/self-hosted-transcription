# self-hosted-transcription

Local speech-to-text on an RTX 4060 (Windows + Docker Desktop). No subscriptions.

- **Speaches** — OpenAI-compatible Whisper API on `:8000`
- **Jellyfin + subgen** — auto-generated `.srt` subtitles for your library
- **n8n** — drop audio in `inbox/`, get text in `transcripts/`

Full walkthrough: [playbook](https://claude.ai/artifact/YYSoYyj4nwSWtcqE8GUpk8)

## Quick start (PowerShell)

```powershell
copy .env.example .env          # set MEDIA_DIR
docker compose up -d
curl.exe -X POST http://localhost:8000/v1/models/deepdml/faster-whisper-large-v3-turbo-ct2
curl.exe http://localhost:8000/v1/audio/transcriptions -F "file=@sample.mp3" -F "model=deepdml/faster-whisper-large-v3-turbo-ct2" -F "response_format=text"
```

Then add a Jellyfin API key to `.env` as `JELLYFIN_API_KEY` and run `docker compose up -d subgen`.

| Service  | URL                     |
| -------- | ----------------------- |
| Jellyfin | http://localhost:8096   |
| n8n      | http://localhost:5678   |
| Speaches | http://localhost:8000   |
| subgen   | http://localhost:9000   |

## Security

- All ports bind to `127.0.0.1`: nothing is reachable from your network. To watch Jellyfin on a TV, change its line to `"8096:8096"`.
- n8n's Execute Command node stays disabled.
- n8n, Jellyfin and Speaches have all had critical CVEs in 2026. Update monthly: `docker compose pull; docker compose up -d`.
- Never commit `.env`. It's already in `.gitignore`.
