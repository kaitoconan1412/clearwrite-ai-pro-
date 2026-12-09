# ClearWrite AI Pro

A free, static academic writing workspace designed for GitHub Pages.

## Features
- English and Bahasa Melayu writing suggestions (offline, rule-based)
- Optional model-powered rewriting through your own secure backend endpoint
- Local phrase-overlap comparison against passages you paste
- Google exact-phrase search shortcuts
- PDF, DOCX and TXT text extraction in the browser
- Download extracted text and review reports; print report to PDF
- Responsive layout for phones, tablets and computers

## Publish on GitHub Pages
1. Create a **Public** repository, for example `clearwrite-ai-pro`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for deployment. Your site URL will look like:
   `https://YOUR-USERNAME.github.io/clearwrite-ai-pro/`

## Important limitations
- The free browser version is not Turnitin and does not access Turnitin's proprietary student-paper, journal or subscription databases.
- Similarity is a basic n-word phrase overlap against text that the user supplies. It is not a plagiarism verdict.
- Offline rewriting is a small set of conservative text substitutions, not a generative AI model and not an AI detector bypass.
- PDF/DOCX parsing uses PDF.js and Mammoth loaded from public CDNs, so document extraction requires internet access. Scanned PDFs need OCR, which is not included.
- Files and text are processed locally in the browser; the optional endpoint receives the text you submit to it.

## Optional real AI endpoint
The frontend can POST to an endpoint configured in **Settings**. The endpoint receives:
```json
{"text":"...","language":"en","tone":"academic","model":"..."}
```
It should return:
```json
{"rewrittenText":"..."}
```
Implement this endpoint on a server you control. Keep provider API keys on the server in environment variables. Never put a secret API key in `index.html`, GitHub Pages JavaScript, or a public repository. Configure CORS and authentication on the backend.

## Privacy
Do not paste confidential, sensitive, or personally identifying information. GitHub Pages content is public when the repository is public.


Updated similarity display: includes a Turnitin-style percentage meter, progress bar, per-reference percentages, and matching phrase highlights. The score is calculated only from the draft and reference passages supplied by the user; it is not an official Turnitin score.
