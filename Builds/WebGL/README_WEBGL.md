# Requirement Hunter: Neon Deadline - WebGL Build

## Run Locally

Do not open `index.html` directly from the file system. WebGL needs an HTTP server.

From this folder, run:

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then open:

`http://127.0.0.1:8765/index.html`

## Current Local Test Server

During setup, the local server was started at:

`http://127.0.0.1:8765/index.html`

## Notes

- Browser tab must be focused for keyboard controls.
- Desktop build remains available separately in `Builds/Phase9_Windows`.
- WebGL build was generated with compression disabled for simple local serving.

