# media-inference-worker

Client for the Higgsfield inference endpoints (text-to-image and text-to-video).

Credentials are read from the environment. Nothing secret is tracked in git.

```bash
pip install -r requirements.txt

cp .env.example .env      # then fill in your own HF_API_KEY_ID / HF_API_KEY_SECRET
python generate.py qwen-image-3 "Editorial portrait, hard flash, 35mm grain"
```

Or export them directly instead of using `.env`:

```bash
export HF_API_KEY_ID=...
export HF_API_KEY_SECRET=...
```

Other endpoints and raw requests are in `RUNBOOK.md`.
