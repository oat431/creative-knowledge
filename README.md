---
title: "Creative Knowledge"
tags:
  - creative
  - writing
  - film
  - overview
  - index
created: 2026-12-30
---

# Creative Knowledge

An Obsidian vault about making things and looking at them closely: writing, film, photography, music, and design and brand. It holds what I need to know to finish a piece of my own, and to say why somebody else's piece works.

> **Status:** just started (2026-12-30). This README is the map; the folders below are planned and arrive one at a time. Film comes first.

## Pre-flight: set up `~/knowledge_base`

This repo is part of a series that lives side by side in one folder, `knowledge_base` in your home folder. Notes and agent skills point at each other with paths like `~/knowledge_base/swe-knowledge/…`, so the folder name and the repo names matter.

1. **Create the folder** if you don't have it yet (once per machine):

   ```powershell
   New-Item -ItemType Directory -Force ~\knowledge_base
   ```

   On Linux or macOS: `mkdir -p ~/knowledge_base`
2. **Clone into it.** Keep the default folder names. Clone this repo, plus any others from the series you want:

   ```bash
   cd ~/knowledge_base
   git clone https://github.com/oat431/creative-knowledge.git
   ```

3. **Open it in Obsidian** as a vault from `~/knowledge_base/creative-knowledge`.

| Repo | What it holds |
|---|---|
| [swe-knowledge](https://github.com/oat431/swe-knowledge) | Software engineering: SWEBOK v4, six Bodies of Knowledge, ship-day checklists |
| [cs-knowledge](https://github.com/oat431/cs-knowledge) | Computer science body of knowledge |
| [ai-knowledge](https://github.com/oat431/ai-knowledge) | AI engineering |
| [general-knowledge](https://github.com/oat431/general-knowledge) | Thai curriculum ป.1–ม.6, humanities, book notes |
| [occupation-knowledge](https://github.com/oat431/occupation-knowledge) | Occupations by lineage of work, including the software engineer career paths |
| [creative-knowledge](https://github.com/oat431/creative-knowledge) ← this repo | Creative work: writing, film, photography, music, design and brand |
| [document_template](https://github.com/oat431/document_template) | Document templates for spec-driven development |
| [hermes_config_backup](https://github.com/oat431/hermes_config_backup) | Hermes agent souls, skills and the setup runbook |
| [oralita_md](https://github.com/oat431/oralita_md) | Personal notebook: fitness, home lab, papers, musicals |

`~` is your home folder: `C:\Users\<you>` on Windows, `/home/<you>` on Linux, `/Users/<you>` on macOS. Don't rename the cloned folders: links between repos rely on the names.

## Vault map

One general folder first, then one folder per craft, then the packs.

| Folder | What will live there | Status |
|---|---|---|
| `00_CREATIVE/` | What every craft shares: an overview, a map of the bodies of knowledge, interviewing, rights and real people | ⬜ next |
| `01_WRITING/` | Reviews, stories, scripts, wishes, and writing about food and travel | ⬜ planned |
| `02_FILM/` | How films are built, how to watch closely, how to write about them | ⬜ first craft |
| `03_PHOTOGRAPHY/` | Seeing, taking and reading photographs | ⬜ planned |
| `04_MUSIC/` | Listening, and musicals | ⬜ planned |
| `05_DESIGN_AND_BRAND/` | Design, and how to build a brand | ⬜ planned |
| `99_PACKS/` | Interview questions, shapes and checklists, one pack for each kind of piece | ⬜ next |

⬜ not started · 🟨 draft · ✅ done. An empty craft is an open slot, not a gap: it fills up when there is a real reason to write it.

## Four processes, one spine

Every craft is studied through the same four questions. They come from the [National Core Arts Standards](https://www.nationalartsstandards.org/) (US), which use one frame for dance, media arts, music, theatre and visual arts.

| Process | Question |
|---|---|
| Create | How does an idea become a piece? |
| Present | How does it reach people? |
| Respond | What do I see or hear, what does it mean, and is it good? |
| Connect | What does it have to do with my life, and with its time and place? |

## Bodies of knowledge behind it

I found no single body of knowledge for creative work the way SWEBOK covers software engineering, so each craft gets its own baseline: one from abroad and one from Thailand.

| Craft | Global | Thai |
|---|---|---|
| Writing | ✅ [QAA Creative Writing](https://www.qaa.ac.uk/docs/qaa/sbs/sbs-creative-writing-24.pdf?sfvrsn=8601b481_4) (UK), ✅ [WPA Outcomes Statement](https://wpacouncil.org/aws/CWPA/asset_manager/get_file/350909?ver=3890) (US) | Thai curriculum, writing strand · 🔎 TPQI, writer |
| Film | ✅ [Eduqas A-level Film Studies](https://www.eduqas.co.uk/media/2vzaeag1/eduqas-a-level-film-studies-spec-from-2017-e-2804.pdf) (UK) | 🔎 TPQI, film industry |
| Photography | ✅ [AQA A-level Photography](https://www.aqa.org.uk/subjects/art-and-design/a-level/art-and-design-7206/specification/subject-content/photography) (UK) | 🔎 TPQI, photographer |
| Music | ✅ [QAA Music](https://www.qaa.ac.uk/the-quality-code/subject-benchmark-statements/subject-benchmark-statement-music) (UK, 2025) | Thai curriculum, music strand · 🔎 TPQI, Thai music |
| Design and brand | ✅ [QAA Art and Design](https://www.qaa.ac.uk/the-quality-code/subject-benchmark-statements/subject-benchmark-statement--art-and-design) (UK, 2026). Nothing solid for brand yet | 🔎 TPQI, graphic design for books |

✅ = source opened, and studied in full when its craft is written. 🔎 = seen only as a title in the [TPQI list](https://tpqi-net.tpqi.go.th/search-qualifications) (Thailand Professional Qualification Institute). Checked 2026-12-30.

## What lives somewhere else

- **School arts and Thai language:** the curriculum strands are in [general-knowledge](https://github.com/oat431/general-knowledge). This vault links to them and doesn't repeat them.
- **Creative jobs:** how to enter one and grow in it is in [occupation-knowledge](https://github.com/oat431/occupation-knowledge).
- **The writing assistant:** [ghost-writer](https://github.com/oat431/ghost-writer) will load the packs from here. This vault is what to know; that repo is what to do.
- **My reviews and interview answers:** private, and not in this repo.

## Conventions

- **Language:** notes, templates and checklists are in English. Thai is used for Thai terms, example sentences and the interview questions, because the finished pieces are in Thai.
- Each folder starts with a `00_overview`; notes after it are numbered in reading order.
- Notes inside the vault link with `[[wikilinks]]`, without spaces in the name. Notes in other vaults are linked by GitHub URL.
- Frontmatter carries `title`, `tags`, and `created: YYYY-MM-DD`.
- Sources are ones that were really opened. An unknown stays written as unknown.
- Other people's work, such as lyrics, film stills or long quotes, isn't copied in here, because it isn't mine to put in the public domain.

## License

Public domain, under [The Unlicense](LICENSE).
