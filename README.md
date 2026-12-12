# Jesse Coggins GitHub Pages Site

Static portfolio site for [JesseCoggins.github.io](https://JesseCoggins.github.io), built to complement the public GitHub portfolio, LinkedIn profile, and Tableau dashboard. The design is a dark code-editor theme: pages open with a short SQL query and show their content as the query result.

## Contents

- `index.html`: homepage with the about section and the searchable project table
- `project-*.html`: one summary page per project (10 pages)
- `resume.html`: resume page (experience, education, certifications)
- `404.html`: page shown for broken or mistyped links. It uses root-relative paths (`/styles.css`) so it also works on nested URLs.
- `projects.html`: redirect from the old project library URL to the homepage projects section
- `projects.json`: project records that build the homepage table
- `portfolio.js`: loads `projects.json` and handles search, sort and filters
- `styles.css`, `project-table.css`, `project-detail.css`: base layout styles
- `editor-theme.css`: the editor theme colors, fonts and phone layouts. Load it last on every page.
- `assets/project-visuals/`: charts and figures used on the project pages
- `assets/social-preview-wide-v2.png`: link preview image for LinkedIn and other sites (2370 x 892)
- `assets/favicon-v2.svg`, `assets/favicon-32.png`, `assets/apple-touch-icon.png`: browser tab and home-screen icons
- `assets/resume/`: resume PDF (no phone number). Not linked right now; see below.
- `sitemap.xml`, `robots.txt`: search engine files

## Adding projects

Edit `projects.json` to add a project. The homepage reads this file directly; no build command or HTML edits are required. GitHub Pages publishes changes after you commit them.

1. Copy one project record and give it a new permanent ID, such as `PRJ-011`. Never reuse or renumber an existing ID.
2. Set the title, category, tools, tags, finding, finding note, business impact, summary URL and resource links. Use a short qualification where it changes how the result should be interpreted.
3. Add the linked case-study page and any figures before publishing. The easiest start is a copy of an existing `project-*.html` page, which already has the top bar, theme and footer. Put figures in `assets/project-visuals/` and add the new page to `sitemap.xml`. Relative links should be relative to the website root; external links use HTTPS.
4. Put the record where you want it in the default featured order. Sorting changes the display order, never the ID.

Counts, categories, tags and search update automatically. There is no ten-project limit. Tools are the short visible list; tags can contain additional searchable methods. `links` is a list of objects with `label` and `href`. All required text fields must be nonempty; IDs and summary URLs must be unique.

To preview locally, run `python -m http.server` in the site directory and open the local URL. Opening the HTML as a file cannot load the project data. The desktop table stacks into labeled entries on phones.

## Resume

`resume.html` is edited by hand. Each entry is a `resume-item` inside the Experience, Education or Certifications list.

The PDF download button is hidden in an HTML comment near the top of `resume.html`. To show it again, delete the comment markers around the `resume-download` link. The button points to `assets/resume/Jesse_Coggins_Resume.pdf`, so replace that file whenever the resume changes.

## Link preview

LinkedIn caches link previews. After changing `assets/social-preview-wide-v2.png`, save the new image under a new file name, update the `og:image` and `twitter:image` tags in `index.html` (and `resume.html`), then run the page through LinkedIn Post Inspector. A Featured link on a LinkedIn profile keeps its old image until it is removed and added again.
