# Jesse Coggins · Data analytics portfolio

[Open the portfolio](https://jessecoggins.github.io/) · [Browse the case studies](https://jessecoggins.github.io/#projects) · [View the GitHub profile](https://github.com/JesseCoggins)

This GitHub Pages site presents ten projects from my WGU coursework. It uses a SQL editor theme. The project table lets visitors search by tool, compare findings and follow each case back to its repository.

## Preview the site

From this directory, run `python3 -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. The table fetches `projects.json` over HTTP. Opening the page as a local file can block that request. No build step is required.

- Use **Ctrl + /** outside a text field to focus search. Each search term can match a different field.
- Choose a project area or select tags under **More filters**. With two or more tags, **All** requires every tag and **Any** accepts any of them. The tag counts reflect the search and area before tag filtering.
- Search and filters update the address. A [PostgreSQL example](https://jessecoggins.github.io/?tag=PostgreSQL#projects) opens the filtered table. On phones, the project area is a dropdown and the rows stack vertically.
- The older `projects.html` address forwards supported filters to the homepage. A separate legacy project address points to the GitHub profile. Keep that redirect independent of the catalog.

## Where to make changes

| File | Purpose |
|---|---|
| [index.html](index.html) | Introduction, navigation, accessible table headings and a fallback GitHub link |
| [projects.json](projects.json) and [portfolio.js](portfolio.js) | Ordered records, validation, search, filters and sorting |
| `project-*.html` | A page for each case, including context, results, figures and source links |
| [styles.css](styles.css), [project-table.css](project-table.css) and [project-detail.css](project-detail.css) | Layout and responsive styles |
| [editor-theme.css](editor-theme.css) | Colors, typography, mobile layout and print styles. Load this stylesheet last. |
| [Project visuals](assets/project-visuals/) and [images](assets/images/) | Workbook views, charts, photos and slide excerpts |
| [resume.html](resume.html) | Experience, education and certifications, maintained separately from the PDF |
| [404.html](404.html) | Missing-page handling with root-relative links for nested paths |
| [sitemap.xml](sitemap.xml) and [robots.txt](robots.txt) | Search discovery |

## Add or update a project

1. Copy a catalog record and assign a unique permanent ID such as `PRJ-011`. The array order controls the default sort. Reserve `All projects` for the area picker.
2. Fill in the title, category, tools, tags, finding, finding note and business impact. Tools are the short visible list. Additional tags and optional aliases improve search. Keep commas and vertical bars out of individual tags and tools because the filters use them as separators.
3. Give the summary a unique local path such as `project-example.html`. Use lowercase letters, numbers and hyphens. Each link needs a label and an HTTP or HTTPS destination, including relative paths. A link labeled `Summary` must lead to that case.
4. Match the page title, category, tool and tag links, position, previous and next pages and repository link. Add the canonical URL to the sitemap. Keep the homepage introduction and profile consistent with the case.
5. Check figures against the cited workbook, notebook or slide. Label the original result and any later evaluation separately. Include descriptive alt text and the image’s actual dimensions. Update the version query on changed assets, including their full-size links.
6. Test a filtered address, browser Back and Forward, a phone layout, keyboard navigation and an unavailable catalog. With scripts disabled, the fallback should still lead to GitHub.

## Résumé and link previews

The PDF in `assets/resume/` remains public at its direct address while the download link is hidden. Check the PDF and HTML independently before enabling the link or publishing a new version.

For a new social preview, use a new image filename and update the Open Graph and Twitter image metadata wherever it appears. Check the rendered preview after deployment.
