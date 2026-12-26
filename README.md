# Jeopardy

A Jeopardy-style trivia game in a single HTML file. It comes with Star Wars, General Knowledge, Music (rock and pop, 1960s–2000s), Christmas and General Fun Facts boards, and you can add your own.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: layout, styling, questions and code |
| `README.md` | This guide |

## Run it

Download `index.html` and open it in a web browser. No installation is needed.

To put it online with GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, then **Save**. After a few minutes it should be live at https://azxfoo-dev.github.io/Jeopardy/

## Play

1. Pick a **Game** and the number of **Players** (1–6). Click a player's name to rename it.
2. Click a tile, read the question, then **Reveal answer**.
3. Mark each player who answered with ✓ (adds the points) or ✗ (subtracts them).
4. **Close tile** keeps the scores. **Back (keep tile)** undoes that tile's scoring.

**New game** resets the scores. Scores are not saved if you reload the page.

## Special tiles

The **Christmas with the Foos** game has two kinds of surprise tile:

- **Christmas Chance:** double points, won or lost.
- **Christmas Wager:** each player bets before seeing the question, up to their score or the category's top value, whichever is higher.

Its Name That Tune clips are not included, so the host plays them. It has no Refresh button, to protect the hand-written questions.

## Themes

Each game has its own colours and background. A new game gets one if its name matches (for example "Space" or "Rock"). Colours set through Gemini replace them in every game until you choose **Restore defaults**. To change a theme in code, search for `LOOKS`.

## Refresh questions

**↻ Refresh** under a category (or **Refresh all questions**) replaces its questions and reopens its tiles. Scores stay.

- Without a Gemini key, it swaps between two built-in sets.
- With a key entered under **Gemini AI**, Gemini writes new ones. Check them, as AI can be wrong.

Refreshing replaces any questions you edited in that category, so download a backup first.

## Edit questions

**Edit questions** lets you add or delete games and categories, and change points, questions and answers. Each category can have 1–10 questions: use **Remove** or **+ Add question**, or cap a whole game at 5 with one button (it drops the extra highest-value questions). Changes are saved in your browser only; they do not update this repository.

- **Download backup** saves your questions as a JSON file.
- **Load backup** restores them.
- **Restore defaults** brings back the original boards.

## Gemini AI

1. Create a key in [Google AI Studio](https://aistudio.google.com/apikey).
2. Open **Gemini AI**, paste the key and press **Test**.
3. Describe a change, press **Ask Gemini**, check the preview, then **Apply changes**.

It can change games, questions, the title and styling. Check its facts before playing.

**Never put your API key in this repository.** It is public.

## Find your way around the code

Search `index.html` for these:

| Search for | What's there |
| --- | --- |
| `<style>` | Look and layout |
| `const DEFAULTS` | Built-in title, colours and questions |
| `function render` | Board and scores |
| `function openClue` | Question pop-up and scoring |
| `/* Manual editor */` | Question editor |
| `/* Gemini */` | AI connection |

If you have edited questions in your browser, choose **Restore defaults** to see changes made to `DEFAULTS` (download a backup first).
