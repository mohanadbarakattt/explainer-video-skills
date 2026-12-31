<h1 align="center">Explainer video skills</h1>

<p align="center"><b>One topic in, one short animated video out. Your AI draws it with code: no filming, no video credits.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Make a 30 second explainer: why does mint feel cold?&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/explainer-video-skills
```

Then ask your AI:

> Make a 30 second explainer: why does mint feel cold?

Free, [MIT](LICENSE), no account.

## Before and after

The first sentence of the video.

| Before | After |
|---|---|
| Did you know that mint feels cold?<br>In this video we will find out why | Mint is not cold<br>It presses the same button cold does |

## What is inside

Words first, then one picture for each sentence, then motion that means something. The scenes are code, so any of them can be changed later.

| Skill | Job |
|---|---|
| `write-explainer` | Facts, three openings, a story shape and a script worth hearing |
| `draw-scenes` | Draws each sentence with code and turns it into a video file |
| `move-with-meaning` | Timing, cameras, hits and text |
| `voice-and-sound` | Times pictures to the voice, then adds sounds and music |
| `review-animation` | Finds weak scenes before viewers do |

**Needs:** Node.js, FFmpeg and Chrome or Edge to make the video file. Without them, the AI can still write the script and the drawings.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/explainer-video-skills`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/explainer-video-skills
/plugin install explainer-video@explainer-video-skills
```

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- Needs Node.js, FFmpeg and Chrome or Edge to make the file. Without them you still get the script and drawings.
- It draws. It does not make lifelike footage.
- Facts without a source stay out, so bring a topic that has some.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/explainer-video-skills/issues) and say what you asked and what came back.


Like this? Tip $5 in crypto: https://nowpayments.io/payment/?iid=5335075414
