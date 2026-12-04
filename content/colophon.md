---
title: "Colophon"
---

This website lives on my ThinkPad X1 Carbon laptop running Ubuntu Linux, typed in Sublime Text. Claude and DeepSeek helped shape and refine the CSS.

### Design & Typography
I made major design changes to this website in **November 2026**, aiming to give it a quiet, letter-like feel as a living thesis and portfolio. The brief to myself was a calm, breathing page: one serif for nearly everything, one accent colour, and plenty of room around the words.

Here is what you are reading:

-   **Body Text:** Set in **Lora**, a contemporary serif with calligraphic roots that stays warm over long stretches of reading. Text is 17px on phones, rising smoothly to 19px on a laptop and 20px on large monitors, with a further 6% bump on running paragraphs and list items. Line height is a relaxed 1.68.
-   **Headings & Site Name:** Set in **Lora** semibold, with the page title in bold. The site name is rendered in Lora Italic, paired with the Gujarati name set in Noto Serif Gujarati. Small section labels (the smallest headings) switch to uppercase Source Sans 3 with wide tracking.
-   **Menu & Small Print:** Set in **Source Sans 3**, a clean humanist sans-serif used across navigation, post subtitles, reading times, image captions, filter pills, marginal notes, and the search box.
-   **Dates & Metadata:** Set in **JetBrains Mono**. It appears in post dates, weekday labels, month and year markers, tags, the table of contents label, and the footer.
-   **Quotes & Emphasis:** Blockquotes and emphasized text use Lora Italic. Blockquotes sit beside a thin blue rule. Captions use Source Sans 3 Italic, while the captions in the full-screen photo viewer shift to Lora Italic.
-   **Marginal Notes:** Asides are set quietly in Source Sans 3 beside a hairline rule, so they read as a pencilled remark rather than part of the main argument.
-   **Code:** Set in **JetBrains Mono**, so inline code and code blocks share the same voice as the surrounding dates and labels.
-   **Hindi & Gujarati:** Set in **Noto Serif Devanagari** and **Noto Serif Gujarati** in the main text (and in **Noto Sans Devanagari** and **Noto Sans Gujarati** in menus, captions, and sidenotes, to match Source Sans 3), set a touch larger than the surrounding text (1.02em) so they sit evenly beside Lora, with more generous line spacing (1.88) so the scripts have room to breathe.
-   **No drop caps:** Earlier versions opened posts with a decorative initial letter. I removed it for clarity and breathability; the first line now begins like every other.

### Sizing & Rhythm
-   **One scale, one rhythm:** All type sizes derive from a single fluid base using a **minor third (1.2) ratio**. At desktop size, metadata is about 13px, UI text about 16px, body 19px, post titles about 23px, and subheadings (H3) about 23px. Section headings (H2) are about 26px. Small type has a floor: UI text never drops below 15px and metadata never below 13px, even on phones. The page title is clamped separately, so it never grows too large or too small.
-   **Reading column:** Sized from the type itself (32 times the base size), so it grows with the text: about 544px on phones and tablets, 608px on laptops, and 640px on large monitors. That keeps roughly 58–62 characters per line in Lora on every screen. On phones the side margins tighten slightly to give each line a little more room.
-   **Line height:** 1.68 for body prose, tighter (1.22) for headings.
-   **Alignment:** Everything is left-aligned with tidy line endings, no forced justification, and no automatic hyphenation. This includes the homepage introduction.

### Colors & Themes
-   **Three themes:** **Paperwhite** (the default: a clean, high-contrast warm white, `#FCFBF8`, with near-black ink, `#232220`), **Mint** (soft pale-green paper, `#F0F4F0`, with charcoal ink, `#2D332F`), and **Dark** (deep charcoal with soft cream text). Switch between them with the reading-settings button at the bottom-right corner of every page; your choice is remembered on your device.
-   **One accent:** A single deep blue, `#00449E`, is used for links, dates, the blockquote rule, and the active menu item. In Dark it lightens to a soft sky blue. Visited links turn a muted violet.
-   **Links:** Underlined in running prose so they are always easy to spot; quiet and underline-free in menus, lists, and the footer.
-   **Paper grain:** Paperwhite, the default, is completely flat, while a very faint grain overlays Mint and Dark.

### Technical Details
-   **Numerals:** Body text uses proportional figures, while tables switch to lining, tabular figures so columns of numbers line up.
-   **Photos:** Images feature rounded corners and a very light warm tint that keeps colours true. Galleries and selected work are styled as taped-on prints with coloured tape in yellow, blue, pink, green, and lilac. Selected work opens in a flip-through card, and photos open in a full-screen lightbox.
-   **Galleries:** Photos sit in a swipeable row that snaps into place, with a scrapbook variant of slightly tilted prints.
-   **Albums:** Rendered as loose stacks of prints that fan out on hover.
-   **Archive:** On wide screens, the year appears as a large ghosted numeral in the left margin with the month in mono beside it, and both follow you as you scroll. On narrow screens, they become sticky headers.
-   **Notes:** Short citations and asides appear as numbered sidenotes in the right margin on wide screens, set in **Source Sans 3** at full text contrast so they stay easy to read at a small size while still sounding like a different voice from the main text. On narrower screens the number becomes a tap-to-open inline note. Longer notes use ordinary footnotes gathered quietly at the end of the page.
-   **Table of Contents:** Sits quietly in the left margin with a reading-progress line on wide screens, expanding only the active sub-headings. On smaller screens it becomes a slim drop-down bar at the top of the page showing your current section.
-   **Navigation:** The menu has dropdowns on large screens and scrolls sideways as a single row on phones.
-   **Signatures:** Pure CSS stamps at the end of select posts feature a dashed inner ring and faint ink texture, available in black, blue, red, and pink.
-   **Motion:** Subtle and minimal, automatically disabled if your device prefers reduced motion.
-   **Print:** Printing switches to black on white at 11.5pt and hides the menu, table of contents, and settings button.
-   **Search:** Powered by **Pagefind**, a fast, browser-based static search styled to match the active theme.

### Credits & Licenses
This site is built upon the open-source work of others:

**Typography**
-   **Lora** — Designed by **Cyreal** (SIL Open Font License 1.1).
-   **Source Sans 3** — Designed by **Paul D. Hunt** for Adobe (SIL Open Font License 1.1).
-   **JetBrains Mono** — Designed by **JetBrains** (SIL Open Font License 1.1).
-   **Noto Serif & Noto Sans, Devanagari & Gujarati** — Designed by **Google** (SIL Open Font License 1.1).

**Software & Infrastructure**
-   **Hugo** — Static site generator (Apache License 2.0).
-   **Hugo BearCub theme** — (MIT License).
-   **Pagefind** — Static search library (MIT License).
-   **Cloudflare** — Hosting and automated builds via Cloudflare Pages.

**Tools & Editing**
-   **Ubuntu Linux** — Operating system.
-   **Sublime Text** — Text editor.
-   **Claude** and **DeepSeek** — AI assistants for CSS editing.