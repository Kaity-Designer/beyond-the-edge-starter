# The prompts

Paste these into Claude Code, one at a time, in this folder.

## Step 2: Taste

```
Use the extract-taste skill on the images in moodboard/. Treat them together as one source called "my-moodboard". Put the canvas in taste/my-moodboard. These adjectives describe what I want: [YOUR ADJECTIVES].
```

Open `taste/my-moodboard/index.html` in Chrome and look at it. If a colour or font is wrong, say so in one sentence and ask Claude to update the canvas.

## Step 3: Brief

Fill in `brief/BRIEF.md` yourself. If you are stuck, ask:

```
Read brief/BRIEF.md and the taste in taste/my-moodboard. Suggest a headline, three sections and the user flows that fit. Do not write any code yet.
```

## Step 4: Build

```
Build my landing page for BEYOND THE EDGE 2026.

1. Read CLAUDE.md, brief/BRIEF.md and the taste canvas in taste/my-moodboard: its :root values, its rules, and the Signature and Application pieces.
2. Before any code, show me a plan: the sections in order, the layout of each, which photo goes where, and the taste rules you will use. Wait for my OK.
3. Build it in site/ with plain HTML and CSS. Copy the taste values as CSS variables. Use only the photos listed in my brief, as WebP in site/images/, with alt text that says what is in each photo.
4. Hero: my headline, the date 18 to 20 December 2026, and one "Get tickets" button that shows a demo message. Keep the footer with the disclaimer and the photo credits.
5. Take screenshots with headless Chrome at 390 px and 1440 px wide. Look at them, compare them with my taste and my brief, and fix the biggest problem first. Repeat until nothing overflows and both sizes look finished.
6. Tell me in five lines what you built and what I should check.
```

## Step 5: Refine (one at a time)

```
The headline is too small on desktop. Make it bigger, keep it on two lines on a phone, then check both sizes again.
```

```
Add a short looping video behind the hero, muted, with a still image for phones and for reduced motion.
```

```
Add one entrance animation to the section titles, in the style of my taste. Respect prefers-reduced-motion.
```

```
Check the page at 390, 768 and 1440 px and fix anything that overflows or looks cramped.
```

## Step 6: Ship

```
npx wrangler login
npx wrangler deploy
```

## No Claude Code tonight?

Use claude.ai or ChatGPT instead. Upload two or three mood board images and paste your filled-in BRIEF.md with this prompt:

```
Act as a senior web designer and front-end developer. From these mood board images, write down the palette (hex), the fonts (Google Fonts) and five layout rules with numbers. Then build one landing page in plain HTML and CSS from my brief below, following those rules. Responsive from 360 to 1440 px. Keep the footer disclaimer. No real forms.
```

Copy the code into `site/index.html` and `site/style.css`, and do the checking yourself in Chrome: View, Developer, Developer Tools, then the phone icon.
