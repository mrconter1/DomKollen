# DomKollen

A web app for browsing Swedish district court (tingsrätt) criminal verdicts and filtering them by court, year and crime-related keywords.

Live: https://dom-kollen.vercel.app

## What it does

The verdicts are public PDFs linked from the site fup.link. Python scripts collect the PDF links, download each verdict, extract the text and count how often keywords such as "narkotika", "rån" or "bedrägeri" appear. The result is a JSON file (`src/data/court_cases.json`, 1454 cases) that the web app reads.

In the app you can:
- filter by court area, year and keyword tags
- sort by newest, oldest, longest or shortest verdict
- open the original verdict PDF from each case card

## How to run the web app

```bash
npm install
npm run dev
```

Then open http://localhost:3000. Built with Next.js 14, Material UI and Tailwind CSS.

## Data scripts

There is no `requirements.txt`; the scripts use `requests`, `beautifulsoup4` and `PyPDF2` (and `keyboard` in `manual_scraping/`).

Simple pipeline in the root folder:
1. `python extract_verdict_links.py` writes `verdict_links.json`
2. `python process_verdicts.py` downloads and analyses each PDF and writes `court_cases.json`, which then goes to `src/data/`

`manual_scraping/` holds a second, browser-assisted pipeline (save the court pages, extract areas and verdicts, download PDFs, process them). See `manual_scraping/README.md`.
