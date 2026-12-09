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
Build my site. Follow CLAUDE.md exactly: read brief/BRIEF.md and the taste in taste/my-moodboard, show me the plan first, then build it in site/, then take screenshots at phone and desktop size with headless Chrome, look at them, and fix what is wrong until both look finished. Use the photos I listed in the brief.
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
