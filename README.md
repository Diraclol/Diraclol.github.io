# junguyen.me

Personal site: [junguyen.me](https://junguyen.me). Who I am, where I've worked, the projects I'm
building, and short write-ups from my homelab incident log.

Static HTML and one hand-written stylesheet. No framework, no build step, no JavaScript beyond the
theme toggle and the resume/CV switcher. Deployed to GitHub Pages by a pinned Actions workflow on
every push to `main`.

## Pages

| File | What |
|---|---|
| `index.html` | About, resume & CV, work, projects, notes index |
| `mactrack.html` | Case study — MacTrack, an offline-first Android nutrition tracker |
| `homelab.html` | Case study — self-hosted infrastructure on a repurposed laptop, incidents and what's queued next |
| `notes.html` | Three incident write-ups: symptom, cause, fix, rule |

## Design

A light content card on a cobalt page, black sidebars, IBM Plex Mono throughout, centered section
headings. Dark mode follows the OS until the toggle pins a choice. Everything visual is a token at
the top of `assets/style.css`; `--frame` recolours the whole page, and `--fill` is the darker blue
used wherever white text sits on a solid block (table headers, the active resume/CV pill).

## Running locally

```
python3 -m http.server
```

then open `http://localhost:8000`. Root-relative links assume a domain root, so opening the files
directly over `file://` breaks a couple of them.

## Keeping it accurate

The homelab numbers come from [STATE.md](https://github.com/Diraclol/Homelab/blob/main/docs/STATE.md). When a stack is
added or removed, update the lede and the table in `homelab.html` and the project caption in `index.html`. The resume and CV
PDFs state a container count too.

## Related

- [MacTrack](https://github.com/Diraclol/MacTrack)
- [Homelab](https://github.com/Diraclol/Homelab)
