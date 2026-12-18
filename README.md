# RoboNav-3D — GitHub Pages edition

Based on the current source of Zahrah-Aqib/RoboNav-3D, not a new algorithm implementation.

## Deploy on GitHub Pages

1. Create a **new public repository** named `RoboNav-3D-GitHub-Pages` at https://github.com/new.
2. Extract this ZIP and upload the contents of the enclosed folder to the root of the new repo's `main` branch. Keep the `backend/` and `home/` file paths intact. Include the empty `.nojekyll` file.
3. Open your new repository's **Settings → Pages**. Under Build and deployment, choose **Deploy from a branch**, then `main` and `/(root)`. Save.
4. After deployment, open `https://zahrah-aqib.github.io/RoboNav-3D-GitHub-Pages/` if that is your account and repo name. The URL is expected, not already created.
5. Click Launch Simulator or Experiments on the home page; wait for the Python runtime to load. Test grid editing, search traces, comparisons, charts and downloads.

## Git commands (optional)

Create an empty GitHub repository first. Then open PowerShell in the extracted folder and run:

```powershell
git init
git add .
git commit -m "Initial GitHub Pages RoboNav 3D"
git branch -M main
git remote add origin https://github.com/Zahrah-Aqib/RoboNav-3D-GitHub-Pages.git
git push -u origin main
```

Then enable Pages in Settings as described above.

## How this differs from the server edition

GitHub Pages cannot run a Streamlit Python server. The cinematic homepage is served as HTML/CSS/JS with the original robot, animation and scroll logic. When you click a navigation button, `app.html` loads Stlite 1.14.0 (Streamlit in the browser using WebAssembly) and installs NumPy, pandas, Matplotlib and ReportLab. All actual searches, experiments and PDF generation use the original Python implementation under `backend/`. No API or existing Streamlit website is embedded. The first use requires internet access to download the runtime and packages. It may be slower and more memory-intensive than a native Streamlit server, particularly on phones or 100×100 simulations.

The Pages app has a browser-only navigation change: the Home is a standalone static page and a Home link returns from the native Streamlit pages. The rest of the simulator/experiment code is unchanged.

## Local preview

Run from this folder:

```powershell
py -m http.server 8000
```

Navigate to http://localhost:8000/ in a modern browser. Do not open index.html directly as a local file; the browser needs HTTP to load the Python source and homepage assets.

## Verification

Run `python -m unittest discover -s backend/tests -v` for original algorithm checks. The Python unit tests and native Streamlit pages passed. In a local browser serving this static site, the homepage rotated on scroll, the simulator ran a real search, the comparison reproduced A* cost 15 vs Greedy cost 39, the default experiment batch completed, and the PDF file downloaded with a valid PDF header. External CDN loading took about 30–40 seconds on first launch in testing. Confirm your actual public deployment and other download controls separately. The Hugging Face Docker edition is the recommended full server-based deployment if browser compatibility is a problem.

Original repo: https://github.com/Zahrah-Aqib/RoboNav-3D
