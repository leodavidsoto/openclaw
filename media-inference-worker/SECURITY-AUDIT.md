# Security audit: media-inference-worker

Audit of `https://github.com/framepipe-dev/media-inference-worker` at commit
`eab94b0` (single commit, single branch `main`, authored 2026-08-26).

The copy in this directory is that upstream source with the credential handling
rewritten. Upstream git history is deliberately not preserved: its only commit
contains a live secret.

## Verdict

The code is clean. The credential handling was not, and is the reason this copy
exists rather than a plain clone.

## Code review

`generate.py` (~80 LOC) posts a prompt to a Higgsfield inference endpoint, polls
the returned `status_url` with capped exponential backoff, and prints the
resulting media URL. Behaviour matches the documentation. Reviewed for and found
absent: obfuscation, `eval`/`exec`, `subprocess`/`os.system`, `pickle`,
`base64`-wrapped payloads, sockets, network calls to any host other than
`platform.higgsfield.ai`, and install-time hooks. The sole dependency is
`requests`. No indicators of compromise.

## Finding: live credentials committed to a public repository

Severity: high. Upstream tracks a `.env` containing a real
`HF_API_KEY_ID` / `HF_API_KEY_SECRET` pair for Higgsfield, a paid inference
service. The endpoints behind that key are billable video and image generation
(Veo 3.1, Kling 3.0, LTX 2.5 Pro, Minimax H3, GPT-Image-2, Qwen Image 3).

The upstream README describes the credentials as copied from a service account
the author does not administer, with no knowledge of remaining credit or
rotation schedule. Ownership of the key is therefore unclear, and the key is
readable by anyone who has cloned the repository since it was published.

Remediation is rotation in the Higgsfield console. Removing the file from a
working tree does not revoke a key that has already been published, and the
value remains reachable in upstream commit `eab94b0` regardless of any later
commit. Purging upstream history is worthwhile but secondary to rotation.

## Changes in this copy

- Deleted the tracked `.env`; added `.env.example` with placeholders.
- Added `.env` to `.gitignore`.
- `load_env()` now treats a local `.env` as optional and returns early when it
  is absent, instead of raising on a missing file.
- Added `credentials()`, which fails with an actionable message when the two
  variables are unset rather than surfacing a bare `KeyError`.
- README and RUNBOOK document supplying your own credentials.

No live key is present in this directory.

## Usage

```bash
pip install -r requirements.txt
export HF_API_KEY_ID=... HF_API_KEY_SECRET=...
python generate.py qwen-image-3 "Editorial portrait, hard flash, 35mm grain"
```

`.env.example` may be copied to `.env` instead; that path is gitignored.
