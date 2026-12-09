# From Prompt to Website: your workshop template

This repository is empty on purpose. There is no website in it yet. Tonight you go from a mood board to your own live website, and every site in the room will look different because every mood board is different.

Everyone builds for the same fictional event, **BEYOND THE EDGE 2026**, a freeride weekend in St. Moritz. The event is the same for everyone. The look is yours.

## What you need

- A laptop with **Google Chrome** and **Node.js** (nodejs.org, the LTS version)
- A **GitHub** account
- **Claude Code** with a Claude Pro plan, or an Anthropic API key (we set this up together)
- A free **Cloudflare** account (dash.cloudflare.com/sign-up)

## The six steps

| Step | What you do | Where it goes |
|---|---|---|
| 1. Mood board | Collect 6 to 10 images that feel like the site you want | `moodboard/` |
| 2. Taste | Let the extract-taste skill turn your mood board into colours, fonts and rules | `taste/` |
| 3. Brief | Fill in the name, the words, the sections and what visitors can do | `brief/BRIEF.md` |
| 4. Build | Give Claude the build prompt. It plans, builds, looks at its own work and fixes it | `site/` |
| 5. Refine | One change per prompt. Check on phone and desktop | `site/` |
| 6. Ship | Put it live on Cloudflare and post your link in the chat | your URL |

The prompts for every step are in `PROMPTS.md`.

## Set up (together, at the start)

1. On GitHub, open this template and click **Use this template**, then **Create a new repository**. Make it **Public**.
2. Clone it to your laptop and open the folder in your terminal.
3. Install Claude Code and log in:

   ```
   npm install -g @anthropic-ai/claude-code
   claude
   ```

4. Install the taste skill (choose Claude Code when it asks):

   ```
   npx skills add https://github.com/ibelick/skills --skill extract-taste
   ```

## Ship (at the end)

```
npx wrangler login
npx wrangler deploy
```

Wrangler prints your link, something like `https://beyond-the-edge.YOUR-NAME.workers.dev`. Open it on your phone, then post it in the chat.

Save your work to GitHub as well:

```
git add .
git commit -m "My Beyond the Edge site"
git push
```

## Folders

| Folder | What it is |
|---|---|
| `moodboard/` | Your reference images. Kept on your laptop only, never published (see `.gitignore`) |
| `taste/` | What extract-taste makes from your mood board: a canvas with your palette, fonts and rules |
| `brief/` | `BRIEF.md`, the content and structure of your site |
| `site/` | Your website. Only this folder goes online |
| `CLAUDE.md` | The rules Claude follows while it builds. You do not need to edit it |

## Rules

- Keep the footer disclaimer. This is a fictional event.
- Credit your photographers in the footer.
- No real sign-up forms. Do not collect anyone's data.
- Use photos you are allowed to use: the Beyond the Edge library, or Unsplash with the photographer's name.
- Mood board images are references only. They do not go on your site.
