# ClipGenius AI

A self-hostable web app that uploads a long video, transcribes speech with faster-whisper, ranks candidate clip windows, crops clips to a chosen aspect ratio, burns in captions, adds keyword-based emojis, and packages MP4s plus editable SRT files into a ZIP.

## Run with Docker (recommended)

1. Install Docker.
2. In this folder run:

   ```bash
   docker build -t clipgenius .
   docker run --rm -p 8000:8000 -v clipgenius-work:/app/work clipgenius
   ```

3. Open http://localhost:8000

The first captioned job downloads the Whisper model (default `base`) and may take several minutes. For faster/lighter processing use `-e WHISPER_MODEL=tiny`; for better transcription use `small` or `medium` (more RAM and time).

## Run without Docker

Install Python 3.11+, FFmpeg (including ffprobe), and DejaVu fonts, then:

```bash
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

Open http://localhost:8000

## Notes and limitations

- This is a working starter app, not a hosted service. It needs a computer/server with FFmpeg and enough memory/CPU to process videos.
- "AI highlights" currently uses transcript-based ranking (context words, questions, exclamations, and transcript density). It is a useful baseline, not a guarantee of viral performance.
- Emoji selection is keyword-based. Caption accuracy depends on audio quality and language support in the selected Whisper model.
- Portrait and square outputs use center-cropping. Face-aware reframing is not included yet.
- Keep the server private or add authentication, upload limits, rate limits, and automatic job cleanup before public deployment.
- Large video uploads need adequate disk space. Jobs are stored in `work/`.


## Deploy as a public website with Render

This repository includes `render.yaml` for Render Blueprint deployment.

1. Create a GitHub repository and upload the contents of this folder.
2. Sign in to Render and choose **New → Blueprint**.
3. Connect the GitHub repository and apply the blueprint.
4. Wait for the Docker build and first model download to finish.
5. Open the `onrender.com` URL Render assigns to the service.

The included blueprint uses a paid Starter web service and a 10 GB persistent disk; confirm current pricing in Render before deploying. Video processing is CPU-intensive and may take several minutes. Do not deploy this publicly for untrusted users yet: add authentication, upload-size limits, rate limiting, and job cleanup before opening it to everyone. Never upload private or sensitive videos to a public instance.
