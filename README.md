# AI Governance, Risk & Safety profile site

<<<<<<< HEAD
Personal site for fellowship: **Profile**, **Research**, a public **Blog** and a **Learning journal**.
It runs on GitHub Pages.

---

## File map

```
_config.yml            name, links, CV, domain, "last updated"
CNAME                  custom domain (GitHub Pages)
=======
A small personal site for fellowship applications: **Profile**, **Research** and a public **Learning journal**.
It runs on GitHub Pages and needs no installs. Every update is a file edit on github.com.

---

## 1. Put it online (one time)

1. On github.com click **+ → New repository**. Any name works (e.g. `ai-governance`), set it to **Public** → **Create repository**.
2. Click **uploading an existing file**, select **everything inside this folder** (including `_config.yml`, the `_` folders, `CNAME` and `.gitignore`) and drag it in → **Commit changes**.
3. **Settings → Pages** → *Deploy from a branch* → branch **main**, folder **/ (root)** → **Save**.
4. **Custom domain** (`aminouadamou.com`, set in the `CNAME` file):
   - At your domain registrar, add DNS records for the apex domain — four `A` records pointing to
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     — and a `CNAME` record for `www` pointing to `<your-username>.github.io`.
   - In **Settings → Pages → Custom domain**, enter `aminouadamou.com` → **Save**. Once the DNS check passes, tick **Enforce HTTPS** (can take up to an hour).
   - Optional but recommended: verify the domain under your GitHub account's **Settings → Pages** to prevent domain takeover.
5. If your domain is different, change it in both `CNAME` and `url:` in `_config.yml`.

## 2. Fill in your details

Open `_config.yml` → click the pencil icon → edit `name`, `title`, `email`, `linkedin` → **Commit changes**.

**Add your CV:** upload your PDF into the `assets` folder named exactly `cv.pdf` (lowercase)
(open `assets` → **Add file → Upload files**). The "View my CV" buttons switch on automatically.
Alternatively, paste a share link into `cv_url` in `_config.yml`.

The conference paper in `research.html` is hidden until you fill it in: search for `[Conference paper title]`, fill in title, year and link, then delete the `{% comment %}` and `{% endcomment %}` lines around it.

## 3. Everyday updates

| You want to… | Edit this file |
|---|---|
| Add a learning-journal entry | Create a new file in `_journal/` (see below) |
| Add a certificate | `_data/credentials.yml`: copy a block, change the text |
| Move a roadmap item to *in progress* / *done* | `_data/roadmap.yml`: change `status:` |
| Update "Where I am now" | `_data/now.yml` |
| Change the "updated" date in the badge | `last_updated:` in `_config.yml` |

**New journal entry:** open the `_journal` folder → **Add file → Create new file** →
name it `YYYY-MM-DD-short-title.md` (e.g. `2027-01-15-nist-ai-rmf-course.md`) →
paste the contents of `templates/journal-entry.md`, fill it in → **Commit changes**.
It appears at the top of the Journal and on the home page within a minute or two.

Tips
- Keep the three `---` lines and the `key: value` lines at the top exactly as they are; write freely below them.
- In YAML files, keep the indentation (two spaces) the same as the existing blocks.
- If the site stops updating, open the **Actions** tab on GitHub: a red ✗ shows which file has a typo.

## File map

```
_config.yml            your name, links, CV, domain, "last updated"
CNAME                  your custom domain (GitHub Pages)
>>>>>>> 2ba0cf4 (Publish profile site)
_data/now.yml          "Where I am now" list
_data/credentials.yml  certificates
_data/roadmap.yml      learning roadmap
_journal/              one Markdown file per journal entry
<<<<<<< HEAD
_blog/                 one Markdown file per blog post
templates/             copy-paste template for new entries (not published)
index.html             Profile page
research.html          Research page
blog.html              Blog archive
journal.html           Learning journal page
assets/css/style.css   design (colours, fonts)
assets/cv.pdf          ← add CV here
=======
templates/             copy-paste template for new entries (not published)
index.html             Profile page
research.html          Research page
journal.html           Learning journal page
assets/css/style.css   design (colours, fonts)
assets/cv.pdf          ← add your CV here
>>>>>>> 2ba0cf4 (Publish profile site)
```
