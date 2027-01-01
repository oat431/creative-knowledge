---
title: "Creative Knowledge"
tags:
  - creative
  - arts
  - domain-map
  - overview
  - index
created: 2026-12-30
---

# Creative Knowledge

An Obsidian vault about making things and looking at them closely, from words to taste. It holds what I need to know to finish a piece of my own, and to say why somebody else's piece works.

> **Status:** 🟨 growing. Every folder has a README. Done: [the domains of creativity](00_CREATIVE/01_domains-of-creativity.md) and the histories of [Words](01_WORD/README.md), [Sound](02_SOUND/README.md), [Stage](03_STAGE/README.md), [Still image](04_STILL_IMAGE/README.md), [Moving image](05_MOVING_IMAGE/README.md), [Object](06_OBJECT/README.md), [Space](07_SPACE/README.md) and [Useful thing](08_USEFUL_THING/README.md) (2027-01-01). The other domains still hold topics and short notes, and their histories come one at a time.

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
| [creative-knowledge](https://github.com/oat431/creative-knowledge) ← this repo | Creative work in ten domains, from words to taste, and question packs for ghost-writer |
| [document_template](https://github.com/oat431/document_template) | Document templates for spec-driven development |
| [hermes_config_backup](https://github.com/oat431/hermes_config_backup) | Hermes agent souls, skills and the setup runbook |
| [oralita_md](https://github.com/oat431/oralita_md) | Personal notebook: fitness, home lab, papers, musicals |

`~` is your home folder: `C:\Users\<you>` on Windows, `/home/<you>` on Linux, `/Users/<you>` on macOS. Don't rename the cloned folders: links between repos rely on the names.

## Vault map

One general folder first, then ten domains, then the packs. The cut between domains is one question: **what does the audience meet?**

| Folder | Domain | What lives there | Status |
|---|---|---|---|
| [`00_CREATIVE/`](00_CREATIVE/README.md) | all | The domain map, and what every domain shares: ideas, looking closely, interviewing, rights | 🟨 |
| [`01_WORD/`](01_WORD/README.md) | Words, งานเขียน | Reviews, essays, stories, scripts, wishes. Food and travel writing too | ✅ |
| [`02_SOUND/`](02_SOUND/README.md) | Sound, ดนตรีและเสียง | Songs, scores, performance, sound design | ✅ |
| [`03_STAGE/`](03_STAGE/README.md) | Stage, ศิลปะการแสดง | Theatre, dance, โขน, stand-up | ✅ |
| [`04_STILL_IMAGE/`](04_STILL_IMAGE/README.md) | Still image, ภาพนิ่ง | Drawing, painting, print, **photography**, comics | ✅ |
| [`05_MOVING_IMAGE/`](05_MOVING_IMAGE/README.md) | Moving image, ภาพเคลื่อนไหว | **Film**, series, animation, video | ✅ |
| [`06_OBJECT/`](06_OBJECT/README.md) | Objects, งานปั้นและงานฝีมือ | Sculpture, pottery, carving, textile, jewellery | ✅ |
| [`07_SPACE/`](07_SPACE/README.md) | Spaces, สถาปัตยกรรม | Buildings, interiors, gardens | ✅ |
| [`08_USEFUL_THING/`](08_USEFUL_THING/README.md) | Useful things, งานออกแบบ | Graphic, **brand**, product and fashion design | ✅ |
| [`09_GAME/`](09_GAME/README.md) | Games, เกม | Video games, board games, tabletop campaigns | 🟨 |
| [`10_TASTE/`](10_TASTE/README.md) | Taste, อาหาร | Dishes, menus, drinks | 🟨 |
| [`99_PACK/`](99_PACK/README.md) | for ghost-writer | Interview questions, shapes and checklists | 🟨 |

🟨 in progress: topics and short notes only · ✅ history written and checked. The numbers are labels, not a ranking.

Ten is a choice, not a discovery. Published maps count anything from 5 to 15, and [the domain map](00_CREATIVE/01_domains-of-creativity.md) shows how this one was made.

## Folder shape

```text
NN_DOMAIN/
├── README.md            ← the domain: topics now, its long history later
└── <form>/              ← film, photography, brand: only when a piece needs it
    ├── 00_overview.md   ← what it is, roles, key terms, history
    ├── 00_respond.md    ← how to look or listen closely, and how to judge
    ├── 00_create.md     ← how an idea becomes a piece and reaches people
    └── source.md        ← where every claim comes from
```

A domain is a folder, a form is a subfolder, a genre is a note. A folder with only a README is an open slot, not a gap: it grows when there is a real reason to write.

Writing a domain history? Follow [the writing brief](00_CREATIVE/README.md#writing-brief-for-a-domain-history).

## Making and responding

Every domain is studied through the same four processes. They come from the [National Core Arts Standards](https://www.nationalartsstandards.org/) (US), which use one frame for dance, media arts, music, theatre and visual arts.

| Process | Question | Where it goes |
|---|---|---|
| Create | How does an idea become a piece? | `00_create` |
| Present | How does it reach people? | `00_create` |
| Respond | What do I see or hear, what does it mean, and is it good? | `00_respond` |
| Connect | What does it have to do with my life, and with its time and place? | `00_respond` and the history |

## Bodies of knowledge behind it

I found no single body of knowledge for creative work the way SWEBOK covers software engineering. So each domain has its own baseline, from abroad and from Thailand where one was found. The list is in each README, marked ✅ opened or 🔎 found but not read yet.

## What lives somewhere else

- **My own brand, audio gear and personal notes:** in [oralita_md](https://github.com/oat431/oralita_md).
- **School arts and Thai language:** the curriculum strands are in [general-knowledge](https://github.com/oat431/general-knowledge). This vault links to them and doesn't repeat them.
- **Creative jobs:** how to enter one and grow in it is in [occupation-knowledge](https://github.com/oat431/occupation-knowledge).
- **The writing assistant:** [ghost-writer](https://github.com/oat431/ghost-writer) will load the packs from here. This vault is what to know; that repo is what to do.
- **My reviews and interview answers:** private, and not in this repo.

## Conventions

- **Language:** notes, templates and checklists are in English. Thai is used for Thai terms, example sentences and the interview questions, because the finished pieces are in Thai.
- Each domain folder starts with its `README.md`; each form folder starts with a `00_overview`. Other notes are numbered in reading order.
- Links to a README are normal Markdown links, because every folder has a file with that name. Other notes link with `[[wikilinks]]`, without spaces. Notes in other vaults are linked by GitHub URL.
- Frontmatter carries `title`, `tags`, `created: YYYY-MM-DD` and `status`.
- Sources are ones that were really opened. An unknown stays written as unknown.
- Other people's work, such as lyrics, film stills or long quotes, isn't copied in here, because it isn't mine to put in the public domain.

## License

Public domain, under [The Unlicense](LICENSE).
