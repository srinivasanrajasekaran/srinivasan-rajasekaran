# Srinivasan Rajasekaran · Resume site

A single-page, dependency-free resume site (plain HTML, CSS and JS, no build step), deployed on Vercel.

| File | What it is |
|---|---|
| `index.html` | The whole site: styles, content and scripts in one file |
| `Srinivasan_Rajasekaran_Resume.pdf` | Downloadable resume (ATS-friendly, 2 pages) |
| `Srinivasan_Rajasekaran_Resume.docx` | Word version of the resume |
| `resume-source/resume.html` | Source the PDF is printed from (not deployed) |
| `og.png` | 1200×630 link-preview image (LinkedIn, Slack, X) |
| `resume-source/og.html` | Source of `og.png`; rebuild steps are in its header comment (not deployed) |

## Edit and publish
1. Edit `index.html` (text lives right in the markup).
2. Preview locally: `python3 -m http.server 4173` and open http://localhost:4173
3. Commit and push to `main`; Vercel redeploys automatically.

## Rebuild the PDF
Edit `resume-source/resume.html`, then from that folder:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf=../Srinivasan_Rajasekaran_Resume.pdf resume.html
```

## Visitor analytics
Vercel Web Analytics is enabled on the project and loaded from `/_vercel/insights/script.js`
(skipped on localhost). See visitors, page views, referrers, countries and devices under
**Vercel → srinivasan-rajasekaran → Analytics**. The Hobby plan includes 50,000 events a month;
custom events (such as counting resume downloads) need a Pro team.
