# Aminou Adamou — professional portfolio

Jekyll site for GitHub Pages. This revision retains the existing visual system and URL structure where possible. The custom domain is defined by `CNAME`.

## Content map

| Page | Purpose |
| --- | --- |
| `index.html` | Positioning, focus areas, selected existing evidence and collaboration |
| `about.html` | Professional background, experience and qualifications |
| `research.html` | Exploratory agenda and earlier research record |
| `projects.html` | Available applied work and one explicitly proposed concept |
| `blog.html` | Insights; maintains the existing URL and appears in the main menu once a reviewed article is published |
| `journal.html` | Supporting learning and credentials; linked from About and footer |
| `contact.html` | Relevant invitations and contact details |

## Update content

- Site-wide identity and links: `_config.yml`.
- CV: replace `assets/cv.pdf` with a reviewed PDF or set `cv_url`.
- Credentials and learning roadmap: `_data/credentials.yml`, `_data/roadmap.yml`.
- Journal notes: copy `templates/journal-entry.md` to `_journal/`.
- Applied project: copy `templates/project.md` to `_projects/`, complete the content, then set `published: true`. The proposed concept is currently in `projects.html`; replace it when the real project is ready.
- Insight: copy `templates/insight.md` to `_blog/`, complete and review it, and set `published: true`.
- Earlier work: verified bibliography links are in `research.html`. Add an authorised full-text copy or updated links when available.
- Templates are excluded from the generated site. Never put confidential material in a public GitHub repository, including drafts or excluded files.
noindex unavailable page rather than a broken link. If the repository is public, prior commits may remain visible; withdrawing an item from the live site does not erase Git history.
