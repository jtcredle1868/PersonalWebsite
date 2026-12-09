# Kidzone for Squarespace — setup (about 15 minutes)

Files in this folder:

| File | Goes in |
| --- | --- |
| `kidzone.css` | Website → Pages → **Custom CSS** (paste once, covers all 4 pages) |
| `kidzone-main.html` | Kidzone hub page |
| `k5-zone.html` | K-5 Zone page |
| `up-and-coming-zone.html` | Up & Coming Zone (Grades 6-8) page |
| `teen-zone.html` | Teen Zone (Grades 9-12) page |

## 1. Add the CSS
Pages → scroll to **Custom CSS** (or Website → Design → Custom CSS) → paste the whole of `kidzone.css` → Save.

## 2. Create the pages and the dropdown
1. Pages → **Main Navigation → + → Folder**. Name it **Kidzone**. (A folder is what makes the header dropdown.)
2. Inside the folder, **+ → Blank Page** four times. Names and URL slugs (gear icon → URL slug):

   | Page title | URL slug |
   | --- | --- |
   | Kidzone Home | `kidzone` |
   | K-5 Zone | `k-5-zone` |
   | Up & Coming Zone (6-8) | `up-and-coming-zone` |
   | Teen Zone (9-12) | `teen-zone` |

   Squarespace folders have no clickable parent, so "Kidzone Home" is the first dropdown item. The links in the HTML assume `/kidzone/k-5-zone` etc. If Squarespace gives a different path, edit the three `href`s in `kidzone-main.html`.

## 3. Drop in the HTML
On each page: **Edit → add a Section → Blank → Add Block → Code**. Paste that page's HTML file. **Untick "Display Source"**. Save.
- In the section's settings set **Section width: Full** and padding to **0** so the colored background runs edge to edge.
- Hide the page title/header banner if the template shows one.

JavaScript inside Code Blocks needs the **Business plan or higher**. On lower plans the animations still run (CSS only) but the games won't.

## 4. Customize
- **Colors:** each zone has a `/* THEME */` line in `kidzone.css` — change the hex values.
- **Buttons:** every "book a session" button points to `/contact`. Search for `/contact` to change it.
- **Mascot:** the owl is an emoji in `k5-zone.html`; swap in your own image with `<img>`.
- **Brand fonts:** Fredoka / Poppins / Space Grotesk / Inter load from the `@import` line at the top of the CSS.

## Notes
- **Children's privacy:** the pages collect no personal data. Game progress (stars, XP, best score) is saved only in the child's own browser (localStorage). Every CTA tells the child to ask a parent/guardian, so no child fills out a form (relevant to COPPA).
- Marketing copy is generic. I could not read your live site (outside access was blocked), so match tone, subjects, and any real claims (results, ratings, pricing) to what CORE actually offers. I deliberately left out invented testimonials or statistics.
