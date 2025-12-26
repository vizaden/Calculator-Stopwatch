# Calcu_Stopwatch

A small static web project with a simple calculator and a stopwatch plus a front page that links to both.

## Files

- `front-page.html` — Landing page with links to the tools.
- `calculator.html` — A simple calculator UI (client-side).
- `stopwatch.html` — A stopwatch UI (client-side).

(These files are plain HTML/JS/CSS and live in the project root.)

## How to run

You can open the pages directly in your browser by double-clicking the HTML files (works for most browsers). For best results (and to avoid some browser restrictions), serve the folder over a local HTTP server.

PowerShell (if you have Python installed):

```powershell
python -m http.server 8000
# or, if Python launcher is installed:
py -3 -m http.server 8000
```

Then open:

http://localhost:8000/front-page.html

## Features

- Calculator: basic arithmetic operations.
- Stopwatch: start/stop/reset, lap times (if implemented in `stopwatch.html`).
- Front page: quick navigation to the two apps.

## Notes

- This is a static, client-side project — no server-side code required.
- If you want me to add a license, tests, or a small local-run script, tell me which license or preferences and I can add them.

## Contributing

If you want changes (styling tweaks, accessibility improvements, extra features like keyboard support for the calculator), tell me and I can implement them.

## License

No license file is included. If you'd like a license (MIT, Apache-2.0, etc.), specify which and I will add a `LICENSE` file.
