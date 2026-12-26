# ClearCut

<img src=".github/assets/app.webp" alt="The ClearCut window: export, background and model options on the left, and the place to drop images" width="100%" />

**[Download](https://github.com/LucasHenriqueDiniz/clearcut/releases/latest)** for Windows or Linux · Removes the background of many images at once, on your own computer. Drop a folder, choose how the result should look, and save everything.

- **Get images in:** files, a whole folder, drag and drop, paste, or a folder it watches for new ones
- **Remove the background** with a model that runs on your machine. You choose which one to install, and can fix the mask by hand
- **Finish the image:** trim the empty edges, put a solid color behind, sharpen, resize
- **Get images out:** PNG, WebP, JPEG or AVIF, to a folder or a ZIP, with names that follow a pattern or the text read inside the image

Images only leave the computer if you turn on an online provider in the settings.

## Running it

It needs Node 20, Rust, and Python 3.12 or 3.13.

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate          # on Linux and Mac: source .venv/bin/activate
pip install -r requirements.txt

cd ../frontend
npm install
npm run tauri:dev
```

To make the installer, `python scripts/build-backend-sidecar.py` from the root and then `npm run tauri:build` in `frontend`.

## How it was made

| Folder | What is in it |
| --- | --- |
| `frontend/` | the window: React, Vite and Tailwind CSS |
| `backend/` | the image work: FastAPI, Pillow and [rembg](https://github.com/danielgatis/rembg) |
| `src-tauri/` | the desktop app, in Tauri 2, which starts the backend and talks to the system |

The types of the window come from the backend. After changing `backend/app/schemas/`, run `npm run gen:api` in `frontend`. Before a pull request, `npm run lint` and `npm run typecheck`. [AGENTS.md](AGENTS.md) has the architecture.
