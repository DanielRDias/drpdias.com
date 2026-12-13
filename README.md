# drpdias.com

Personal professional website of Daniel Dias, plus the 3D-printable business card that links to it.

```
site/   static website (deployed as is, no build step)
card/   OpenSCAD business card with QR code
```

## Preview locally

```powershell
python -m http.server 8080 -d site
```

Open http://localhost:8080.

## CV

[site/cv.html](site/cv.html) is the source of the CV. After editing it, regenerate the PDF while the preview server runs:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --no-pdf-header-footer --print-to-pdf="$PWD\site\daniel-dias-cv.pdf" http://localhost:8080/cv.html
```

[daniel-dias-cv-ats.pdf](daniel-dias-cv-ats.pdf) is a separate ATS-optimized resume for job portals. It is kept outside `site/`, so it is not published.

## Deploy (Cloudflare Workers, static assets)

[wrangler.jsonc](wrangler.jsonc) serves `site/` and attaches the custom domains `drpdias.com` and `www.drpdias.com`.

1. Cloudflare dashboard → **Workers & Pages** → **Create application** → **Import a repository** → `DanielRDias/drpdias.com`.
2. Project name `drpdias-com`, build command empty, deploy command `npx wrangler deploy`, preview builds off.
3. If `drpdias.com` or `www` already have DNS records, delete them first; the deploy creates the custom-domain records.
4. Redirect `www` to the apex: **Rules** → **Redirect Rules** → template "Redirect from WWW to root".
5. Email: **Email** → **Email Routing** → forward `hello@drpdias.com` to your personal inbox.

Every push to `main` redeploys. Security headers are in [site/_headers](site/_headers).

## Business card

1. Install [OpenSCAD](https://openscad.org/downloads.html) (includes the Liberation Sans font).
2. Optional, only if the URL changes: `pip install segno pypng` and `python card/make_qr.py`.
3. Export both parts:

   ```powershell
   openscad -D 'part="base"' -o card-base.stl card/business-card.scad
   openscad -D 'part="top"'  -o card-top.stl  card/business-card.scad
   ```

4. In the slicer, load both STLs as **one object with two parts**: base in white, top in black.
   - `style = "raised"` (default): single nozzle; add a filament change at 1.2 mm.
   - `style = "inlay"`: flush and smooth, printed face down on a textured plate; needs multi-material.

Scan the printed QR code with a phone before printing a batch.
