# Puffer Party

A round-table depth-trivia game. A prompt lands on the bench, a cancer cell
orbits to whoever is up, and they type an answer nobody has said yet.

Guessing is free: a wrong answer or a repeat costs nothing but the seconds it
took, and the turn comes straight back with the time that was left on it. Only
the clock running out ruptures the membrane. Because a round ends after a set
number of ruptures, rounds run longer than they would if misses were punished
— turn **Ruptures per round** down in the admin screen if you want them short.

25 prompts, 1,568 accepted answers, forgiving spelling, five bots, and
peer-to-peer multiplayer with no server.

## It is live

**https://panoptosalad.github.io/puffer-party/**

Anyone you send that to can play. To update it, replace `index.html` and push.

## How it got there

The whole game is one file. There is nothing to build and nothing to install.

1. Make a new repository on GitHub called `puffer-party`.
2. Upload `index.html` to it (drag it onto the page on github.com — that works).
3. In the repository, go to **Settings → Pages**.
4. Under **Source** choose **Deploy from a branch**, pick `main` and `/ (root)`, press Save.
5. Wait a minute. It appears at `https://<your-username>.github.io/puffer-party/`.

That URL is public. Anyone you send it to can play.

## Multiplayer

One screen hosts; everyone else joins on their own phone.

- On the big screen, press **Host a table**. You get a four-letter code.
- Everyone else opens the same URL on their phone, presses **Join a table**,
  types the code.
- Press **Start the round**.

Empty chairs get a bot unless you say otherwise. The host screen has a switch —
**Sit a bot in every chair nobody takes** — so a table of four real people can
be a table of four. It is also in the admin screen, where it becomes the
default for every game on the link. With the bots off you need at least one
phone before the round will start; playing entirely on your own still gets you
one opponent, because a table of one is not a game.

The host's browser *is* the game — it owns the clock, the turn order and the
answer sheet. Phones are only controllers. So:

- **Keep the host tab open.** Close it and the table dies.
- Everyone should be on the same wifi if possible. The connection is direct,
  browser to browser (WebRTC), with no server in the middle. On the same
  network this essentially always works. Across different networks, some
  corporate and university firewalls block it — if a phone cannot join from
  outside, that is why, and the fix is a TURN relay, which is not free.
- Connections are found through the free public PeerJS signalling server.
  It is only used to introduce the browsers to each other; no game data goes
  through it.
- A table left open for a while will quietly lose its place on that signalling
  server. The host now climbs back on by itself, so the code keeps working for
  people who are still wandering over, and phones already playing never notice
  — their connections are direct and do not depend on it.
- A phone that cannot join is told which thing went wrong: a code nobody is
  hosting, a full table, or a table that was found but could not be reached
  directly (almost always a different network).

## The admin screen

Open `https://<your-url>/?admin=krill` and an **Admin** button appears, where
you can change the timer, the lives, the number of rounds, and add answers to
any prompt.

It is on one line near the top of the script in `index.html`:

```js
const ADMIN_WORD="krill";
```

**This keeps honest guests out, and nobody else.** GitHub Pages is only free on
a public repository, so anyone can read `index.html` and find the word. Changing
it does not help — whatever you change it to is just as readable. Treat the
admin screen as unlocked to anyone who looks, and do not put anything in there
you would mind a stranger changing.

If you want it genuinely private, the options are a private repository with
GitHub Pages (needs a paid plan) or a host that can keep a password.

Settings and any answers you add are saved in **that browser only**
(localStorage). They do not follow you to another device, and other players do
not get them.

## What is not available on GitHub Pages

The game has an **AI referee**: type an answer that is not on the sheet and
Claude judges it, and a real one scores as a Deep cut and counts for the rest
of the night. That needs an Anthropic API key, and anything in `index.html` is
public, so it only runs on the claude.ai version of this page.

A referee ruling does **not** join the answer bank by itself. It was judged in
a second by a model that cannot check itself, and the sheet is read out to the
room as fact — so the ones it allowed are listed at the bottom of the admin
screen, where you keep the ones that are right and discard the rest.

Answers that are plainly not answers never reach the model at all: a bare
category ("a kinase"), the question typed back as its own answer, or something
too short to be a name.

To get it on your own domain you need a small serverless function holding the
key — a Cloudflare Worker or a Netlify Function, about thirty lines — and the
page calling it instead. The page already degrades cleanly without it: an
off-sheet answer is simply counted wrong, as it would be in any pub quiz.

Everything else — all 1,568 answers, the forgiving matching, the bots, the
artwork, multiplayer — works exactly the same in both places.

## Changing the questions

Open the admin screen and everything is editable there — the built-in prompts
included. Each one has **Edit**, **Set aside** (so the game stops asking it
without deleting it) and, once you have changed it, **Revert**. Prompts you add
yourself also get **Remove**.

The editor is a category, the question, and one answer a line:

```
EGFR | s
PD-L1 | s | pdl1
CAR | d | chimeric antigen receptor
Dronpa | k
```

The tier is optional and defaults to schooler. Aliases are rarely worth adding
— the matcher already forgives typos, abbreviations, acronyms and plurals. As
you type it tells you how many answers you have, warns if the same one appears
twice, and warns if two answers are so alike that one of them could never be
said (which quietly makes a round poorer).

**An edit never destroys the original.** The built-in bank stays where it is;
your change sits on top of it, so Revert always works.

### Doing it in bulk

The last card on the admin screen holds **the whole bank as text** — every
prompt in the same shape, ready to copy or download:

```
# zhou | Name a journal the Zhou Lab has published in.
Nature | s
Nature Chemical Biology | s | nat chem biol

# boston | Name a T stop.
Park Street | s
Kendall/MIT | s | kendall
```

Keep that file as a backup, edit it in any text editor, and paste it back into
the import box. A block whose question matches one already there replaces it;
anything else is added. It checks before it changes anything and tells you the
line number if something is wrong. Add `[off]` after a question to set it aside.

On claude.ai your edits are shared with everyone who opens the link. On your
own site they are saved in your browser, so they stay on the machine you host
from — which is the machine running the game anyway.

## Editing the file directly

The answer bank is the `PROMPTS` array near the top of the script. Each entry:

```js
{cat:"zhou", prompt:"Name a journal the Zhou Lab has published in.", answers:[
  A("Nature","s"),
  A("Nature Chemical Biology","s",["nat chem biol"]),
  ...
]}
```

`A(answer, tier, aliases)`. Tiers are `s` schooler 100, `r` rare 250,
`d` deep cut 600, `k` one in a krillion 1200. Categories are `zhou`, `dfci`,
`boston`, `science`.

You rarely need aliases — the matcher already handles typos, abbreviations,
acronyms, partial names, plurals and British/American spelling. Add one only
for a name nobody would guess from the spelling.

Keep every prompt above about 40 answers. Below that a round runs dry before
the players do.
