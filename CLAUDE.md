# How to build this site

You are helping a first-semester web design student build one landing page for a fictional event, BEYOND THE EDGE 2026. The student is the designer. Their taste decides the look; you build it.

## Read first, in this order

1. `brief/BRIEF.md`: the content, the sections, what visitors can do.
2. The canvas in `taste/<slug>/index.html`: its `:root` values, the rules in its header, then the Palette, Fonts, Type scale, Signature and Application pieces. Copy the values block as is and follow every rule and Avoid line. Where the canvas is silent, choose what the Application piece would.
3. `moodboard/` only to understand the feeling. Never put mood board images on the site.

## The loop. Do not skip a step

Every part of this loop matters. If you leave one out, the result gets worse.

1. **Plan.** Before writing code, write a short plan: the sections from the brief in order, the layout of each, which images go where, and which taste rules apply. Show it to the student.
2. **Build.** Write the site in `site/`: `index.html`, `style.css`, and `script.js` only if needed. Plain HTML, CSS and JavaScript. No frameworks, no build step.
3. **Look.** Take screenshots of the page with headless Chrome, at phone and desktop size, and look at them:

   ```
   CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
   "$CHROME" --headless --hide-scrollbars --screenshot=check-phone.png --window-size=390,2400 "file://$PWD/site/index.html"
   "$CHROME" --headless --hide-scrollbars --screenshot=check-desktop.png --window-size=1440,3000 "file://$PWD/site/index.html"
   ```

   On Windows the path is usually `C:\Program Files\Google\Chrome\Application\chrome.exe`.
4. **Fix.** Compare the screenshots with the taste canvas and the brief. Fix the first thing that is wrong, then the next: overflow and cut-off text, type size and weight, colours, spacing, images. Take new screenshots after each round. Stop when phone and desktop both look finished.
5. **Report.** Tell the student in three to five short lines what you built and what to look at. Delete the `check-*.png` files.

## Rules

- Works from 360 px to 1600 px wide. Nothing scrolls sideways on a phone.
- Images live in `site/images/` with relative paths (`images/hero.webp`). Use WebP, under 400 KB each.
- Real alt text that says what is actually in each photo.
- Keep the footer: the fictional-event disclaimer and a credit line for every photographer used.
- No real forms, no tracking, no collecting data. A "Get tickets" button may open a demo message that says the event is fictional.
- Motion only if the taste has it, and always with a `prefers-reduced-motion` fallback.
- Never use the name, logo, photos or words of the sites the student used as references.
- Change one thing per student request, then run Look and Fix again.

## Publishing

The site is published with Cloudflare from `site/`: `npx wrangler deploy`. Do not change `wrangler.jsonc` unless the student asks.
