# Portfolio website — project context

Personal engineering portfolio for Tyson Chen (CMU MS AI Engineering, ME track; aerospace BS undergrad), used for job search and networking.
Content focus: current AI/ML work first, undergrad aerospace projects second, plus research and (later) publications.
Audience: recruiters and hiring managers (skim for problem, role, results) and engineers (check notebooks and code).

## Stack
- Quarto website project (`project: type: website`); content in `.qmd` and `.ipynb`
- Python via conda env `portfolio-site` (jupyter, matplotlib, pandas, numpy); activate before running Quarto
- Editor: VS Code on macOS; git via GitHub Desktop
- Theme: `[sandstone, light.scss]` (light) + `[darkly, dark.scss]` (dark); both navbars use accent blue `#325d88`; `dark.scss` matches font (Roboto), warm background and accent to Sandstone

## Deploy (Method A)
- `main` = source files; `gh-pages` = built site
- Publish with `quarto publish gh-pages` from the terminal (not GitHub Desktop)
- GitHub Settings > Pages must serve `gh-pages` / root
- `.gitignore`: `/.quarto/`, `**/*.quarto_ipynb`, `/_site/`, `.DS_Store`
- `execute: freeze: auto`; notebooks are saved with outputs and not re-run by Quarto

## Design and content standards
Sources: the CMU "Online Portfolios: From Construction to Presentation" guideline, plus the "not stock" design rules agreed in planning. Check every change against these.

### Overall principles
- Simplicity and clarity first; take only calculated creative risks. No animations, particles, parallax or other effects.
- Consistency across the whole site: same typefaces, font styles, colors and image treatment on every page.
- Balance text and visuals; this is an engineering portfolio, so results, plots and hardware photos carry weight.
- Nothing left from the Quarto scaffold or template defaults (placeholder text, default footer, "Welcome to my website").

### Navigation (CMU)
- Fixed (pinned) top navbar. Site title on the left (Home); everything else on the right.
- 3 main items only: Projects, Research, About. Deeper content goes on sub-pages or dropdowns.
- After a thin divider, quick links (as on nhindsbo.com): Resume (PDF) and Contact (`about.qmd#contact`) with icons, then LinkedIn and GitHub icons. They are visually separate so the main menu still reads as 3 items. On mobile everything collapses into the hamburger menu.
- Work (Projects): 1 click, in the navbar and on the home page.
- Return to Home: 1 click, kept separate from the menu items (the site title/logo on the left).
- About: 1 click, in the navbar.
- Contact: 1–2 clicks, via a submission form (e.g. Formspree); no phone number or email address shown.
- Important content is reachable in at most 1–2 clicks. Test every link and nav item before publishing.

### Landing page
- The home page IS the projects listing (Tyson's decision, 2026-12-17): no separate splash page, so work is 0 clicks away.
- Above the grid, a short header: name, Tyson's positioning line and paragraph, "Seeking positions in …", and Resume / About me / Contact buttons. Keep it short so project cards show on the first screen.
- `/projects/` redirects to the home page (`aliases` in `index.qmd`); the navbar "Projects" item and the site title both go home.

### About / resume page (CMU)
- Present, past and what Tyson is looking for next.
- Link to the current resume PDF (`files/`).
- Professional headshot.
- Contact form lives here or is linked from here.

### Project / case-study pages (CMU)
- Include only projects that show ability and are relevant to target roles. Order them strongest first (AI/ML before aerospace).
- Use the same format on every project and clearly label academic projects (listing `categories`, e.g. `Academic`, `Research`, `AI/ML`, `Aerospace`).
- Page layout (modeled on nhindsbo.com/projects/refueling-satellite; template: `projects/cal-poly-dbf-propulsion/index.qmd`):
  - Header (`body-classes: project-page` hides Quarto's title block): eyebrow line "Place · years", title, large subtitle, 2–4 sentence summary
  - Summary blurb is a high-level hook for non-technical readers (recruiters): open with the real-world problem and why the approach matters, then why the skills carry over to current techniques. No jargon or math in the blurb; technical explanation goes under "What I/we did".
  - Meta box right under the summary: Role, Team (collaborators/advisor), Timeline, Tools
  - Related documents: "Read in browser" + "Download PDF" links and a collapsible iframe preview
  - Key-result stat tiles, then a large top image (Tyson doesn't use the term "hero image"; say "top image" or name the photo)
  - Sections, in order: The problem, My role, What we did, Results and limits, Reflection
  - Floating table of contents on the left (`toc: true`, `toc-location: left`, `toc-title: "On this page"`)
  - Optional compact repo button in the header: `[<i class="bi bi-github"></i> GitHub](url){.repo-button}` (half-height style in `styles.css`)
  - Bottom: three-slot nav (`.nav-prev` | `.nav-all` | `.nav-next`); update neighbours' links when adding or reordering projects
  - Slide images: trim white borders and drop slide chrome (header bar, logo/name footer)
- Tools live in the header meta box rather than a separate section, so readers see them right away.
- Listing order uses an `order:` field in each project (lower = first); listing shows image, title, subtitle, categories.
- Tell the story with a focus on Tyson's individual contribution: process, decisions, limitations and challenges, deliverables and outcome. In team projects, say who did what.
- Name the technical tools, methods and frameworks used.
- Reflection: what was learned and ideas for future work.
- Notebooks are supporting detail below the summary. Use `code-fold: true` so results show first.
- Use only high-quality images that directly show the work.

### Visual identity (not stock)
- One accent color (Sandstone blue `#325D88`, lightened in dark mode), used consistently for links, buttons, navbar and plots.
- Shared Matplotlib style matched to the site palette, applied in every notebook so figures look consistent.
- Project thumbnails: all 16:9, with a similar treatment (key result plot or clean render on a plain background).
- Typography: Roboto throughout. Any heading-font or size tweaks go in SCSS and apply site-wide.
- Real photos: headshot, plus aerospace build and test photos.
- Finishing details: favicon (simple monogram), custom footer with links, `open-graph: true` for link previews.

### Accessibility (CMU)
- Alt text or a descriptive caption on every image.
- Readable color contrast in both light and dark modes (check with the WebAIM contrast checker).
- Descriptive link text (no "click here"). External links are clearly external.
- Works well on mobile. Embedded PDFs always have a download link.

### Promotion (CMU)
- Once live, the site link goes on the resume, LinkedIn profile and online applications.

## Page-type specifics
- Aerospace pages: PDF reports (iframe + download link) and photo grids (lightbox)
- Videos: unlisted YouTube/Vimeo preferred (`{{< video >}}`); Google Drive `/preview` or Box embed iframe as a fallback
- Later: Shinylive or Hugging Face Space demo, publications listing from YAML

## Folder conventions
- One folder per project under `projects/<lowercase-hyphen-name>/` with `index.qmd`, notebooks, `thumbnail.png`
- The project grid listing with categories lives on the home page (`index.qmd`)
- Shared files in `files/` (resume PDF) and `images/`

## Pre-publish checklist
- All navbar and in-page links work; Home, Projects and About are each 1 click away
- Every image has alt text or a caption
- No secrets, API keys, tokens or private paths in notebook outputs
- No file over 100 MB; large PDFs are compressed and videos hosted externally
- Readable on a phone and in both light and dark modes
- Resume PDF is the current version; no leftover scaffold text

## Working with Tyson
- Tyson writes the project text. Keep his voice and content; edit only for clarity, grammar and consistency.
- After every edit to his writing, list each change (original → new) in the reply so he can review it.
- Ask before inventing facts (tools, dates, credits, captions). If unsure, leave it out rather than guess.
- Never publish personal contact details: no phone numbers on the site or in PDFs (resume shows email only). Check every page of a PDF before adding it.

## Coding style
- snake_case
- Succinct docstrings
- Comments at the end of the code line, explaining less-than-trivial parts

## Status
- [x] Existing user-site repo reused; old site backed up on branch `old-site`
- [x] Quarto scaffold committed to `main`
- [x] Sandstone/darkly theme + navbar in `_quarto.yml`, `dark.scss`, placeholder pages
- [x] First `quarto publish gh-pages` + Pages source set to `gh-pages`
- [x] About page (bio, headshot, resume PDF, contact form)
- [x] Landing page (home = header + project listing)
- [ ] Project listing + first AI/ML and aerospace project pages
- [ ] Visual identity: shared Matplotlib style, 16:9 thumbnails, favicon, footer, open-graph
- [ ] Run pre-publish checklist; add site link to resume and LinkedIn

## Build log (what exists now; read before continuing)
Last updated 2026-12-23. Live at https://tchen2021.github.io

### Site-wide
- `_quarto.yml`: favicon `images/favicon.png` (TC monogram, Roboto Bold #f8f5f0 on rounded #325d88 square, 192px); pinned navbar; title "Tyson Chen" left; right: Projects, Research, About | Resume (`files/tyson-chen-resume.pdf`), Contact (`about.html#contact`), LinkedIn, GitHub icons. `link-external-icon` + `link-external-newwindow` on. `resources: files/`.
- `light.scss`: Sandstone with accent-blue navbar and links (`#325d88`). `dark.scss`: darkly with Roboto, warm grays (bg `#24231f`, text `#e9e5dc`), single accent `#8fb3d9`, navbar padding/link sizes copied from Sandstone so the navbar height is identical in both modes (59.5px; was a bug).
- `styles.css`: navbar quick-link divider; project page components (`.project-header`, `.project-eyebrow`, `.project-title`, `.project-subtitle`, `.project-meta`, `.project-docs` + `.pdf-preview`, `.stat-row`/`.stat`, `.repo-button`, `.video-embed`, `.project-nav`); `.project-page #title-block-header {display:none}`; white background behind plots in dark mode.
- Links inside YAML/listing that point at an anchor must name the page (`about.html#contact`); a bare `#contact` gets rewritten to the home page.

### Pages
- `index.qmd`: home page = header (Tyson's positioning text, grammar-edited) + project grid listing (`projects/*/index.qmd`, 2 columns, sorted by `order:`, fields image/title/subtitle/categories, `#project-listing` div) + FIFA thumbnail CC BY credit below. `body-classes: home-page` hides the title block (`.home-header`, `.home-name`, `.home-tagline` in `styles.css`). `aliases: projects/index.html` keeps the old listing URL working. Project pages' "All projects" links point to `../../index.html`.
- `about.qmd`: trestles template, headshot `images/headshot.jpg` (resized, no metadata), bio (Tyson's text, grammar-edited), Education, Formspree contact form (`https://formspree.io/f/mzegezpo`, AJAX submit, honeypot `_gotcha`; tested working).
- `files/tyson-chen-resume.pdf`: public copy of Tyson's December 2026 resume (source: `OneDrive…/Professional Development Career Search/resumes/internship first Semiconductor Aircraft/Chen Thai Sheng (Tyson) Resume.pdf`, Google Docs export). Phone number removed by rebuilding the contact line with PyMuPDF (redact the line, re-insert email | LinkedIn | `tchen2021.github.io` in the embedded EB Garamond, blue + underlined, links re-added, centered at x=306); PDF title "Tyson Chen – Resume". Repeat this for every new resume version: the originals always include the phone number.
- `research.qmd`: placeholder ("Coming soon.").

### Projects (in listing order)
- `projects/fifa-data-engineering-ml/` (`order: 3`, first): FIFA Player Dataset (CMU 14-763 Systems and Toolchains course project, individual, Fall 2026). Text from `~/Downloads/project content FIFA data engineering machine learning language model fine tuning.pdf`; content from `OneDrive…/14763 Sys Tool Chains for AI Eng/project/FIFA_data_machine_learning_LM_fine_tuning_engineering_project` (repo `github.com/tchen2021/FIFA_data_machine_learning_LM_fine_tuning_engineering_project`, checked: no secrets). Tyson asked to keep his original wording in the blurb, stat tiles, The problem and The approach (exception to the blurb-hook rule); analytics/LM/valuation text grammar-edited. Static figures (no notebook embeds; notebooks linked on GitHub): `images/pipeline.png` (from `~/Downloads/fifa_pipeline.png`), `nationalities.png` (top 20 re-plotted from printed q3fun4 output), `lm_loss.png`, `mlp_loss.png`. Collapsible callouts for Q&A, sample pairs and technical appendix. Buttons: GitHub + Hugging Face adapter (`huggingface.co/tchen2021/qwen3-sql-lora`). Thumbnail: Tyson's Creative Commons match photo (left) + white simple-icons tool glyphs on #1e3a57 (right), rendered from HTML with headless Chrome. Photo: Wikimedia Commons "2022 FIFA World Cup Germany 1–2 Japan (21)" by Hossein Zohrevand, Tasnim News Agency, CC BY 4.0; credit line (with "cropped and combined with tool icons") at the bottom of the project page and below the listing on the home page `index.qmd`. Keep both credits if the thumbnail stays. Kafka publisher/consumer terminal screenshots (`images/kafka_producer.png`, `kafka_consumer.png`): TextEdit window painted out, username and file paths blurred (never publish the originals). No demo video (Tyson's choice); cloud timings unavailable (future work). Next → Gauge Master.
0. `projects/gauge-master/` (`order: 5`): Gauge Master, CMU 24-678 Computer Vision for Engineers, Fall 2026 (team of 4; Tyson built the gauge reader). Text from `~/Downloads/gauge master project content.docx`; follows his outline (The problem, What we did, Results, Next steps; no stat tiles; thumbnail photo also shown at the top of the page). Final report (43 pp; Sec. IV.A rewritten to say the hardware was assembled and tested, placeholder ref [5] removed and refs renumbered, patched with PyMuPDF since there is no LaTeX source) + presentation (11 slides) PDFs in `files/`; Drive demo video; slide 2 photos upscaled 2x + sharpened; thumbnail = panel crop of `IMG_8367.JPG` (EXIF/GPS stripped). Repo button → `github.com/tchen2021/gauge_master` (`jira.env` deleted and gitignored 2026-12-12; the token is still in git history until revoked). Previous ← FIFA; Next → Eigenfaces.
- `projects/eigenfaces/` (`order: 7`): Eigenfaces, CMU 24-678 PS8 + optional PS8-2 (individual). Option 2 notebook format: `index.qmd` case study with `{{< embed eigenfaces.ipynb#<label> >}}` figures (labels histogram, pca-3d, eigenfaces, confusion-matrix, accuracy-sweep; captions/alt text set as `fig-cap`/`fig-alt` in the notebook cells). `eigenfaces.ipynb` is a site copy of `OneDrive…/24678_Computer_Vision/ps8/ps8.ipynb`: raw YAML front-matter cell, `__main__` guard removed and the last cell split per output (outputs untouched, not re-run). Quarto links notebooks to `eigenfaces-preview.html` (has a Download button); a manual `{download}` link to the .ipynb gets rewritten to .html, so don't use one. Page numbers come from the notebook run (61.4% variance, 36.0% at 8 PCs, 74–75% plateau), which differ from Tyson's report (unseeded shuffle); report PDF intentionally not posted. Intro paragraph is a plain-language hook (Tyson's request: recruiters first, technical detail under What I did). Previous ← Gauge Master; Next → Vulture.
1. `projects/senior-capstone-vulture/` (`order: 10`): Vulture senior aircraft design capstone, Cal Poly 2024–2025. Text from Tyson's Word doc `~/Downloads/project content – senior aircraft design.docx`. Previous ← Eigenfaces. Repo + Wraith Aerospace website buttons; Design Review (53 pp) and Product Brochure (12 pp) PDFs in `files/`; slide images trimmed of slide chrome; top image has no caption (Tyson's choice). Next → DBF.
2. `projects/cal-poly-dbf-propulsion/` (`order: 20`): Cal Poly DBF propulsion lead, SAE Aero Design 2024. Text from the team technical design report (signature page removed from the public copy) and Tyson's edits. Takeoff photo = thumbnail and top image; tunnel test-stand photo grid; prototype flight video (Google Drive `/preview` iframe). Subteam member names intentionally omitted. Previous ← Vulture; Next → Flight Testing.
3. `projects/cal-poly-flight-testing/` (`order: 30`): Cal Poly flight-testing class, 2025. Exempt from the case-study section format (Tyson's choice): follows his `~/Downloads/portfolio flight test content.docx` (header blurb, Team/Tools, five reports, RV-7A + SR22T photo pair with a shared `.group-caption`, What I learned, Drive video, control-room photo); `toc: false`. Report PDFs in `files/`: confidentiality notice removed (notice-only page 2 deleted in reports 1–2, box redacted on covers of 3–5), titles set. Photos with no EXIF/GPS; classmate cropped out of the SR22T photo; username/password sticker blurred in the control-room photo (never publish the originals). Previous ← DBF.
- When adding a project: give it an `order:`, put AI/ML first (lower numbers), and update the neighbours' prev/next links.

### Workflow notes
- Render: `conda activate portfolio-site && quarto render`; check pages with headless Chrome screenshots (desktop 1280px and phone ~500px) before publishing.
- Publish only after Tyson approves: commit to `main`, push, `quarto publish gh-pages --no-prompt`, then confirm the Pages build and key URLs return 200.
