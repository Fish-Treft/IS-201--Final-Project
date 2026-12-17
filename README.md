# Fisher Treft – IS 201 Final Project Website

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | **Professional** home page (Bootstrap 5): hero, About, Strengths, Contact |
| `resume.html` | **Professional** HTML résumé (not a PDF), with jump links and a Print button |
| `lacrosse.html` | **From-scratch page** about lacrosse (this is the URL you submit as your scratch page) |
| `lacrosse-game.html` | **AI web app**, *Lax Snake*, a lacrosse-themed Snake game (HTML, CSS, and JS all in one file) |
| `css/style.css` | Styles for the professional pages (colors and résumé font at the top) |
| `css/lacrosse.css` | The linked stylesheet the scratch page requires |
| `images/` | Your headshot, your strung-head photo, and an original field diagram |

## Where each requirement is covered

**General**
- Professional look: Bootstrap 5 with a navy and gold theme and readable contrast everywhere.
- HTML résumé: `resume.html`.
- No broken content: every local image and link was checked. ⚠️ Replace the generic social links (see below).

**Scratch page (`lacrosse.html`)**
1. Unordered list inside an ordered list: the "How a Game Works" section (`<ol class="game-flow">`).
2. Image not from the theme: `images/strung-head.jpg` (your photo) and `images/lacrosse-field.svg`.
3. Embedded YouTube video: the "Watch" section (plays once the site is hosted).
4. On-page anchors: the top nav (`#history`, `#video`, …) and the "Back to top" links (`#top`).
5. Custom background: `body` in `css/lacrosse.css` (turf-green color with stripes).
6. Linked stylesheet `css/lacrosse.css`: many style rules, font colors, font families, and divs `.page-wrapper`, `.hero-block`, `.content-card`, `.two-col`, `.stat-row`/`.stat-box`, `.callout`.
7. Live Tableau embed: the "Interactive Data" section (iframe to Tableau Public).
8. Navigation back to the professional pages: the "← Home" and "Résumé" links in the nav and footer.
9. Link to the web app: the "Play the Game" button.

## Already filled in
- Name, photo (`images/profile.jpg`), résumé content from your PDF, LinkedIn, and email.
- The résumé uses Times New Roman at 10.5pt with a 16pt name, the same as your PDF. Change `--resume-font` and `--resume-size` at the top of `css/style.css` if you want something else.
- Your phone number and street address were left off on purpose, because the site is public.

## Optional edits (search for `EDIT`)
- Nothing required. Your lacrosse story and stick photo are on `lacrosse.html`.

## Host it on GitHub Pages
1. Create a new **public** repo on GitHub (for example `is201`).
2. Click **Add file → Upload files**, drag in *everything in this folder* (keep the `css` and `images` folders), and commit.
3. Go to **Settings → Pages**, set Source to *Deploy from a branch*, choose `main` and `/ (root)`, and save.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/is201/`.
   - Professional site: `…/index.html`
   - Scratch page to submit: `…/lacrosse.html`
5. Open both pages online to confirm the YouTube video and the Tableau viz load. Embeds don't work from your local files.

## Changing the embeds
- **YouTube:** in `lacrosse.html`, change the ID after `youtube.com/embed/`.
- **Tableau:** find a viz on public.tableau.com, copy the `/views/WorkbookName/SheetName` part of its URL, and paste it into the iframe `src` (keep `?:showVizHome=no&:embed=true`).
