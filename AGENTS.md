# AGENTS.md – instructions for AI agents

Personal homepage of Prof. Dr. Stefan Stiene (Hochschule Osnabrück), published at https://sstiene.github.io/.
It is level 1 of three: personal page → module pages (HS-Osnabrück specifics) → generic lectures
(e.g. https://sstiene.github.io/grundlagen_der_ki/). If this file conflicts with what the human says in the chat,
the human wins.

## Layout

```
_quarto.yml   Quarto website project, renders into docs/
index.qmd     THE CONTENT – work here (German and English side by side)
stil.css      layout, derived from grundlagen_der_ki/index.html (header, tiles, chips, boxes)
seite.html    language switch + animated network background (included after body)
bilder/       hs-logo.png (university logo, not freely licensed)
docs/         rendered output – committed, GitHub Pages serves main:/docs. Do not edit by hand.
```

## Rules

1. **Always change German and English together.** Mark content with `{lang="de"}` / `{lang="en"}`;
   the CSS shows only the active language. Spans without attributes must still get a class (`[text]{.c}`),
   otherwise the brackets are printed.
2. The language choice uses the localStorage key `uebersichtLang` – the same key as the lecture overview pages,
   so the choice carries over between pages on sstiene.github.io. Do not rename it.
3. Keep the look consistent with the lecture overview pages (colours `--blau`, `--lila`, tile style). If the
   overview design changes there, follow here.
4. No third-party content that loads from other hosts (fonts, trackers, embeds). The footer states this.
5. Nothing private: no internal processes, grades, credentials. Those belong in Moodle/Stud.IP.
6. Only verified facts about the person; sources are the HS profile page and what Stefan states.
7. Build and check: `quarto render`, then open `docs/index.html` via a local server
   (`python -m http.server -d docs`), check DE, EN and a narrow (mobile) window.
8. Stefan commits and pushes himself (GitHub Desktop). Agents only change files.
9. GitHub-facing text (README, AGENTS.md, commit messages) in English; page content in German and English.
