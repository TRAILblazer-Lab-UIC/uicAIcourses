# Explore Undergraduate AI Courses at UIC

This course browser covers the 83 AI-related undergraduate courses in the University of Illinois Chicago 2026–2027 Undergraduate Catalog. Those 83 courses make up 90 catalog listings. Graduate-only courses at the 500 level and above are left out. A few listed courses are limited to graduate or professional programs. The widget marks them Program-restricted.

The widget is self-contained. It has no database, server or outside libraries. It makes no network requests. Links to the UIC catalog open in a new tab.

Live demo: https://trailblazer-lab-uic.github.io/uicAIcourses/

Course titles, descriptions and prerequisites are quoted word for word from the UIC catalog. They were checked on November 5, 2026. Claude, an AI assistant, wrote the plain-language guide for each course from the catalog text. The guides are unofficial.

## Files

| File | Contents |
|---|---|
| `index.html` | The widget as a full page, used for the live demo |
| `uic-ai-courses.js` | The widget as one script file |
| `uic-ai-courses-embed.html` | The widget as one paste-in block with a `<div>` and a `<script>` |
| `UIC-AI-Courses-Guide.pdf` | The printable course guide, linked from the widget header |

## Adding it to another site

Option 1 is to paste the code. Copy everything in `uic-ai-courses-embed.html` into the page's HTML at the spot for the widget.

Option 2 is to load the script from this site.

```html
<div data-uic-ai-courses></div>
<script src="https://trailblazer-lab-uic.github.io/uicAIcourses/uic-ai-courses.js" defer></script>
```

Option 3 is an iframe. Use it for a CMS that strips `<script>` tags.

```html
<iframe src="https://trailblazer-lab-uic.github.io/uicAIcourses/" title="Explore Undergraduate AI Courses at UIC"
        style="width:100%;height:1400px;border:0"></iframe>
```

To link straight to a course, add its code to the page URL. One example is `https://trailblazer-lab-uic.github.io/uicAIcourses/#course=CS-412`.

### Options for the `<div>`

| Attribute | Values | Default |
|---|---|---|
| `data-tab` | Starting tab: `explore`, `pathways`, `ready` or `saved` | `explore` |
| `data-heading-level` | Heading level of the widget title, from 1 to 4. The other headings follow it. Use 1 on a page with no other main heading. | `2` |
| `data-deeplink` | `on` keeps the open course in the URL hash | off |
| `data-pdf` | URL of the PDF for the download button | `https://trailblazer-lab-uic.github.io/uicAIcourses/UIC-AI-Courses-Guide.pdf` |

The widget runs inside a Shadow DOM. The host site's CSS cannot change its look. Its own CSS stays inside it.

## Accessibility

The widget and the PDF aim to meet WCAG 2.1 Level AA. Automated axe-core checks and keyboard, zoom, text-spacing and screen reader structure tests run before each release. The widget works from 320 px screens up to desktops. It supports keyboard use, screen readers, Windows High Contrast and reduced motion. Display options let visitors enlarge text and widen spacing. My list is saved only in each visitor's own browser.

## Undergraduate catalog information only

All courses come from the UIC Undergraduate Catalog. Some courses run only in some semesters. Check with the department or an advisor before you plan a schedule.
