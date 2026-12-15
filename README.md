# MedicineWise Bangladesh

**Know Your Medicine. Protect Your Health.**

MedicineWise Bangladesh is an independent, open-source health-literacy initiative focused on medicine-safety education for people in Bangladesh. It aims to make reliable medicine information easier to understand through accessible Bangla and English learning resources.

> **Important:** This project is educational only. It does not diagnose, prescribe, recommend treatment, or provide personalized dosing advice. Never start, stop, or change a medicine based only on this website.

## Current features

- Responsive single-page learning website.
- English and Bangla interface toggle.
- Search across topic titles, summaries, and keywords.
- Category filters for the learning library.
- Clear labels distinguishing demonstration content from professionally reviewed material.
- Accessibility basics: semantic landmarks, keyboard-friendly controls, focus styles, and reduced-motion support.
- Community contribution and source-verification guidance.

## Run locally

The catalogue is loaded with `fetch()`, so use a local web server rather than opening `index.html` directly.

```bash
python -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

## Project structure

```text
.
├── index.html
├── assets/
│   ├── css/style.css
│   └── js/app.js
├── data/medicines.json
├── docs/
│   ├── PROJECT_SCOPE.md
│   └── SOURCES_AND_VERIFICATION.md
└── .github/
    ├── ISSUE_TEMPLATE/
    └── PULL_REQUEST_TEMPLATE.md
```

## Content status and safety

The entries in `data/medicines.json` are learning-topic examples, not a clinical medicine database. They are not product-specific recommendations. Do not present them as verified clinical guidance. Medicine-specific content must have traceable sources and documented review by an appropriately qualified professional before being labelled verified.

## Contribute

Read [CONTRIBUTING.md](CONTRIBUTING.md), [PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md), and [SOURCES_AND_VERIFICATION.md](docs/SOURCES_AND_VERIFICATION.md) before proposing content or code. Health-content contributions should include source details and must not include identifiable patient information.

## Roadmap

1. Build and test the bilingual learning experience.
2. Add source-linked, expert-reviewed public-health learning modules.
3. Develop antibiotic-awareness resources with responsible AMR messaging.
4. Conduct small campus-based health-literacy activities and measure learning outcomes.
5. Improve accessibility, mobile performance, and community contribution workflows.

## Independence

MedicineWise Bangladesh is an independent educational project. It is not affiliated with or endorsed by the Directorate General of Drug Administration (DGDA), the Pharmacy Council of Bangladesh (PCB), or any government authority.

## License

Code is released under the MIT License. Educational content may have separate attribution requirements where indicated.
