# SubmitPal — Academic Manuscript Submission Assistant

A free, open-source web app that helps researchers choose the right journal, review their manuscript, and prepare complete submission packages.

**Live demo:** `https://anitathr.github.io/submitpal`

---

## What it does

Seven-step workflow:

1. **Create project** — enter manuscript details and publication goals
2. **Upload manuscript** — DOCX, PDF, or TXT; AI extracts title, abstract, keywords, cited journals, statistical elements
3. **Journal preferences** — adjustable scoring weights, APC budget, OA preference
4. **Journal finder** — searches OpenAlex for articles matching your manuscript, identifies which journals publish this type of work, checks DOAJ for APC/OA data, uses Claude AI to score and rank
5. **Manuscript review** — writing, structure, consistency, and reporting completeness check
6. **Statistics check** — identifies missing statistical reporting elements, abstract/results mismatches, EQUATOR gaps
7. **Submission package** — generates cover letter, title page template, declarations, author contributions, and submission checklist

---

## Data sources

| Source | What it provides | Key required? |
|--------|-----------------|---------------|
| [OpenAlex](https://openalex.org) | Journal metadata, similar articles, country-affiliation data | No |
| [Crossref](https://crossref.org) | DOI metadata, journal ISSN lookup | No |
| [DOAJ](https://doaj.org) | Open access status, APC amounts, waiver policies | No |
| [PubMed E-utilities](https://eutils.ncbi.nlm.nih.gov) | Article search | No |
| [Anthropic Claude](https://anthropic.com) | AI extraction, scoring, review, generation | **Yes** |

---

## Setup

### Deploy to GitHub Pages

1. Fork this repository
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Your app is live at `https://yourusername.github.io/submitpal`

### Use locally

```bash
# Clone
git clone https://github.com/anitathr/submitpal.git
cd submitpal

# Serve locally (required — file:// won't work for API calls)
python3 -m http.server 8080
# then open http://localhost:8080
```

### Set your API key

1. Open the app → click **⚙ API Settings** in the sidebar
2. Enter your Anthropic API key (`sk-ant-…`)
3. Click **Test & save**

Get a key at [console.anthropic.com](https://console.anthropic.com).

---

## Privacy

- All project data is stored in **your browser's localStorage only** — no server, no database
- Manuscript text is sent to `api.anthropic.com` for AI analysis (subject to [Anthropic's privacy policy](https://www.anthropic.com/privacy))
- Journal searches go to OpenAlex, Crossref, and DOAJ — open academic APIs, no personal data
- Your API key is stored in localStorage and sent only to Anthropic

---

## Important limitations

- **Impact factors** are not shown — Clarivate/JCR requires a paid subscription and SubmitPal does not fabricate this data
- **Acceptance rates** are not shown unless publicly stated by the journal
- **APC data** comes from DOAJ and OpenAlex; some journals are missing — always verify on the official journal page
- **Guide for Authors parsing** requires you to paste the text (CORS blocks direct fetching of publisher pages)
- File extraction works for TXT, DOCX (via mammoth.js), and PDF (via PDF.js); scanned PDFs without OCR will not extract correctly

---

## File structure

```
submitpal/
├── index.html          # App shell
├── css/
│   └── main.css        # All styles
├── js/
│   ├── state.js        # localStorage state management
│   ├── api.js          # All external API calls
│   ├── ui.js           # Shared UI helpers
│   ├── app.js          # Router and init
│   └── steps/
│       ├── step0.js    # Create project
│       ├── step1.js    # Upload & extract manuscript
│       ├── step2.js    # Journal preferences
│       ├── step3.js    # Journal finder (OpenAlex + DOAJ + Claude)
│       ├── step4.js    # Manuscript writing review
│       ├── step5.js    # Statistics check
│       ├── step6.js    # Submission package builder
│       └── step7.js    # API settings
└── README.md
```

---

## Principles

SubmitPal is built around these non-negotiable rules:

1. **Never fabricate data** — missing journal metrics are labelled "Not found", not estimated
2. **Official sources first** — OpenAlex, Crossref, DOAJ are used as ground truth; Claude AI is used for scoring and text generation only
3. **User controls scientific content** — the AI never changes conclusions or statistical values without explicit user approval
4. **Transparent evidence** — every recommendation shows why the journal was recommended and what data is missing

---

## Contributing

Issues and pull requests welcome. Key areas for improvement:

- CORS proxy for Guide for Authors fetching
- DOCX output generation (currently plain text)
- EQUATOR checklist auto-selection
- Institutional APC agreement checker

---

## License

MIT License — free to use, modify, and deploy.
