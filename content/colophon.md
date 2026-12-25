---
title: "Colophon"
layout: "Page"
---

# Colophon

I migrated from Medium and made this website in 2024.{{% sidenote %}}Read my blogging journey [here](https://learningwala.in/blog/my-blogging-journey/).{{% /sidenote %}} This website is made using the Hugo SSG. I started with the Hugo Bear Cub theme in 2024.{{< sidenote >}}At that time, I was very inspired by Bear Blog's radical simplicity.{{< /sidenote >}} I made many changes to the theme over the last two years, adding features I needed during my journey.

For the last few months, I had been thinking of making it a portfolio + blogging site. I wanted to share my selected work in an organized way. I compiled everything together, and in November 2026 I gave it a major visual refresh. I tried putting a whole lot of inline HTML into every page and made animations with my hand-drawn sketches. But after a point, I realized it was all getting out of my control. So I came back and made a simpler version based on Yash Garg's site. Since then, whenever I see someone's site in the IndieWeb BLR group, I add small elements to my site with the help of Claude. One day I was trying a font called Literata. I shared it with an IndieWeb friend, the type designer Pooja Saxena, and found out she had worked on the Literata fonts. It was a wow moment for me to meet one of the "human" contributors to this digital artifact.

Finally, I found the site https://vhbelvadi.com/. I really liked its book-like aesthetics, so I copied some elements from there. I saw Malay's old website and took the idea of sidenotes and margin notes from there, especially the philosophy of Edward Tufte. I took the homepage idea from Rasagy's website. Maybe one or two more websites served as inspiration, and here you go: what you see is my portfolio-cum-blog site.

The site is now built around a single idea: **a quiet, readable page**. There are only two themes, **Paper** and **Dark**, and everything is tuned for long reading: muted paper, soft black ink, two typefaces, and colour photographs that are gently softened rather than stripped of colour. The site is also, in a small way, low-tech in spirit — static, no tracking, no decoration that does not earn its place, and images that never fight the text for attention.

This website lives on my ThinkPad X1 Carbon, running Ubuntu Linux, as a Hugo site folder. I make changes to the CSS and Markdown locally. I use AI to edit CSS. I use the free chat versions of Claude and DeepSeek, not the terminal version, and I do not give them access to all my files. I ask about a specific problem, review the code, understand it, and then implement it. For content, I do not use AI except for checking spelling and grammar. All the content is written by hand in my pocket notebook, Sublime Text, and a simple notes app.

After making changes locally, I push them to my GitHub repo, which is connected to Cloudflare Pages. It runs the build command, rebuilds the site, and deploys the changes. In a few minutes, my changes are live on the domain learningwala.in, which I purchased from GoDaddy.

*This website is not possible without inspiration from people / websites :*

* hiran.in 
* Yash Garg 
* Rasagy Sharma
* Malay
* VH Belvadi
* LOW←TECH MAGAZINE

### Design & Typography

- **Body & Headings:** Set in **Alegreya**, a calligraphic serif. The body text is set slightly heavier than regular (weight 460), with bold at 700. Text is hyphenated, with a measure of 34 (roughly 70–75 characters a line on a desktop) and a line-height of 1.68.
- **UI, Captions & Notes:** Set in **Source Sans 3**, a humanist sans-serif that stays legible at small sizes. It appears in navigation, subtitles, captions, sidenotes, dates, tags and labels on taped prints.
- **Code:** Set in the monospace font already on your device, so there is nothing extra to download.
- **Quotes & Emphasis:** Blockquotes and emphasis use Alegreya Italic, set beside a thin ink-blue rule.
- **Sidenotes & Sketches:** Following the information design philosophy of **Edward Tufte**, short asides sit in the right margin on wide screens. Rough sketches can sit in the margins without borders or shadows, dissolving into the paper colour. On smaller screens they become tap-to-open inline notes.
- **Epigraphs & Fullwidth Figures:** Quotes can open a section in italic Alegreya; photographs can break out of the reading column into both margins.
- **Hindi & Gujarati:** Set in **Noto Serif Devanagari / Gujarati** in the main text and **Noto Sans Devanagari / Gujarati** in menus and notes.
- **Numerals:** Old-style figures in prose, lining in headings and tables. No drop caps.

### Layout & Navigation
- **Homepage (The Grid):** The homepage is a single ruled grid that doubles as the index. My name and a short introduction sit under a thick ink-blue bar at the top left; the sections of the site (Educator, Artist, Blog, Notes, Wiki, About) are blocks laid out around it, each separated by a fine dark rule. It replaces the traditional navigation bar entirely. The layout is modelled on the homepage of Rasagy Sharma's own site, rebuilt here in my own type and colours.
- **Fill on Hover:** Hovering over, or tabbing to, a block fills it with the accent ink, turns the text to the paper colour, and reveals a small arrow. The same fill is used for the footer cells and for rows in the Selected Work list. On touch screens, where there is no hover, the arrow stays faintly visible.
- **Minimal Header:** On interior pages, the header is stripped down to the site name and a quiet "Index" link.
- **Tufte Sub-Navigation:** Sub-sections (e.g. selected work, offerings) use quiet italic tabs. The active page is marked with a small ink-blue asterisk and bold roman text.
- **Universal Footer:** A quiet, uppercase row of links at the bottom of every page. On the homepage it becomes a row of small ruled cells along the bottom of the grid.
- **Section Lists:** Each entry shows its date, title, subtitle and clickable tags. The ten newest entries show first, with a quiet "See more ↓" to reveal more.
- **Archive:** A plain list by year and month, with small filters above it.
- **Contents Bar:** Long posts can switch on a slim bar fixed to the top, showing the current section as you scroll.

### Technical Details
- **Paper & Ink:** The paper is a muted warm grey (`#E6E3DC`) and the ink is a soft black (`#1B1A18`). Dark uses a warm charcoal (`#1B1A18`) with soft off-white ink, so the two themes read as one family.
- **Colour Photographs:** Every image keeps its colour, but is slightly desaturated and softened — easy on the eyes, never bright or loud. Hovering brings a little of the colour back.
- **Selected Work:** The one decorated moment on the site. A custom shortcode displays photographs as taped-on prints, rotated slightly with muted coloured tape so the grid feels like a scrapbook. A plainer list view sets each piece as a row with its year, title, and subtitle.
- **Galleries & Albums:** Photos sit in a swipeable row; albums are loose stacks of prints. Clicking opens a full-screen lightbox.
- **Bookshelf & Wiki:** Book covers at a fixed height; wiki topics as dashed cards.
- **Search:** Powered by **Pagefind**, a fast browser-based static search.
- **Print & Motion:** Printing switches to black on white and keeps sidenotes in the right margin, like a research paper. Motion is minimal and respects reduced-motion settings; interactions are deliberately calm and never bounce.

### Colours & Themes
- **Two themes:** **Paper** and **Dark**, switched from the reading-settings button in the bottom-right corner. The colours come from a shared set of variables, so a theme change carries across the site.
- **One accent:** A muted slate blue, `#2F4A68`, for links, blockquote rules and the active tab marker. In Dark it lightens to `#9DB0C6`.
- **Quiet edges:** Thin rules separate sections. Taped prints and albums keep a soft shadow; the reading surface itself stays flat.