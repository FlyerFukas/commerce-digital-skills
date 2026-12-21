# Commerce Digital skills

<p align="center">
  <img src=".github/kapak.gif" alt="Five product questions, each matched to the behavioural psychology book that answers it" width="100%">
</p>

<p align="center"><b>Ask Claude why people do not buy, or do not come back, and get an answer grounded in five behavioural psychology books.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-0b2545" alt="license: PolyForm Noncommercial"></a>
  <a href="skills/"><img src="https://img.shields.io/badge/Claude%20Code-6%20skills-D97757" alt="Claude Code: 6 skills"></a>
  <a href="README.tr.md"><img src="https://img.shields.io/badge/language-Turkish-0b2545" alt="language: Turkish"></a>
</p>

<p align="center">
  <a href="#install">Install</a> · <a href="#the-skills">The skills</a> · <a href="#ethics">Ethics</a> · <a href="#what-is-left-out">What is left out</a> · <a href="README.tr.md">Türkçe</a>
</p>


## Install

```bash
git clone https://github.com/FlyerFukas/commerce-digital-skills
mkdir -p ~/.claude/skills
cp -r commerce-digital-skills/skills/* ~/.claude/skills/
```

Open a new Claude Code session and describe the problem, for example: "People reach my pricing page and leave. Use commerce-digital." It picks the book that fits, or several.

## The skills

| Skill | Book | Ask it about |
|---|---|---|
| `commerce-digital` | The guide | Anything. It finds the right book and applies the shared ethics check |
| `commerce-digital-cialdini` | Robert Cialdini, *Influence* | Trust, social proof, first purchase |
| `commerce-digital-ariely` | Dan Ariely, *Predictably Irrational* | Pricing, plans, the pull of "free" |
| `commerce-digital-hooked` | Nir Eyal, *Hooked* | Habits, notifications, coming back |
| `commerce-digital-kahneman` | Daniel Kahneman, *Thinking, Fast and Slow* | Framing, defaults, reading your own test results |
| `commerce-digital-sutherland` | Rory Sutherland, *Alchemy* | Problems the logical fixes did not solve |

Each book skill holds product patterns and a glossary. The skill files are in Turkish; Claude can answer in your language.

## Ethics

These ideas can be used to trick people, so the guide sets one line: show a fact that is true, never invent one. It has a list of dark patterns to avoid, such as fake countdowns and hidden cancel buttons, and points to the Turkish and EU rules that cover them. It is not legal advice.

## What is left out

Chapter summaries and long quotes are not here, for copyright reasons. Marks such as `ch01` in the files point to those summaries. The Sutherland skill is based only on the opening part of the book. The ideas belong to their authors, so please buy the books.

## Licence

Source-available. Free for personal use, study and research under [PolyForm Noncommercial 1.0.0](LICENSE). Commercial use needs a licence, see [COMMERCIAL.md](COMMERCIAL.md).
