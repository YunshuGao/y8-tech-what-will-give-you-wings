# Y8 Tech · Term 2 2026 · What Will Give You Wings

Student-facing teaching hub for Year 8 Technology, Term 2 2026.
Unit: **What Will Give You Wings** (Engineered Systems — Flight — Balsa Wood Glider).

Teacher: Ms Yunshu Gao · Arthur Phillip High School, Parramatta NSW.
Aligned to NSW NESA Technology Mandatory 7–8 Syllabus (2023).

## Live site

https://yunshugao.github.io/y8-tech-what-will-give-you-wings/

## Structure

- `index.html` — landing page, unit hero, 5 phase tiles, big ideas.
- `term2.html` — full term overview: 5 colour-coded phases, 22 lesson cards, key dates, exemplar links.
- `assessment.html` — assessment brief, 8-criterion rubric, grade bands, submission checklist.
- `lessons/l01.html … l22.html` — one page per lesson with intentions, success criteria, Do Now / I Do / We Do / You Do / Exit, 3-tier differentiation, resources, prev/next navigation.
- `exemplars/glider-design-template.html` — 3-view + isometric drawing sheet with labelled dimensions.
- `exemplars/force-diagram.html` — SVG aerofoil showing lift / weight / thrust / drag with Bernoulli streamlines.
- `exemplars/test-data-table.html` — flight-test data recording sheet with 3 trials × 3 flights and glide-ratio column.
- `assets/style.css` — single stylesheet (navy + teal core, 5 phase colours, sky-blue aerospace accent).

## Rebuilding the site

The HTML is generated from `../_build/unit_data.py` (one source of truth shared with the
paperwork and slides builders). The build script is under `_build/` and is gitignored.

```bash
cd "D:/NEW_YunshuGao_2026_Teaching/8 Technology_2026_EngSys/_GitHubHub"
python _build/build_hub.py
```

## Deploying

Deployment is scripted end-to-end. Run from `_GitHubHub/`:

```bash
bash _build/deploy.sh
```

The script initialises git, creates the `y8-tech-what-will-give-you-wings` repo on
GitHub under the `YunshuGao` account (or pushes to it if it already exists), enables
GitHub Pages on `main` / `/`, sets the homepage URL, polls for the live site, and
spot-checks four key URLs.

## Design language

- **Navy** `#1F3A68` — core brand, headings.
- **Teal** `#14B8A6` — phase 2, CTAs, teal-dark accents.
- **Amber** `#F59E0B` — phase 3, key dates.
- **Orange** `#F97316` — phase 4, "bring to class" callouts, drag force.
- **Green** `#10B981` — phase 5, exit badges, success, lift force.
- **Sky blue** `#0EA5E9` — aerospace accent for force diagrams, streamlines, design template header.

## Copyright

Lesson sequences, exemplars and stylesheet © 2026 Yunshu Gao.
Students and colleagues at Arthur Phillip High School may use freely for classroom purposes.
