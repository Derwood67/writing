# Writing My First Essay

A kid-friendly essay writing app for 4th and 5th graders, aligned to North Carolina's English Language Arts standards for writing and language conventions.

Live app: https://claude.ai/artifact/2BC6UNZYiSmnzfmWTKHZ1q

## What's inside

The whole app is one file, `index.html`.

- **Essay parts.** A clickable "essay hamburger" explains each part of an opinion, informative or narrative essay in simple words.
- **Videos.** Links to kid-level writing lessons on YouTube (they open in a new tab).
- **Example.** A labeled sample essay for each essay type.
- **Template.** Fill-in boxes with sentence starters that build a first draft.
- **Write & grade.** Claude scores the essay on a 20-point rubric (Focus, Organization, Support, Word choice, Grammar and spelling), highlights mistakes, explains each one in kid-friendly words, and offers fixes. Students can save a printable PDF report.
- **Notes.** Saved to each student's own account.
- **Teacher tab.** Visible only to the owner and editors. It shows each student's mistakes by type, the skills more than half the class needs, and small groups of three made from students with the most similar needs.

## Standards

| Skill | NC 2017 SCOS (in use through 2026–27) | NC 2026 ELA SCOS (starts 2027–28) |
|---|---|---|
| Opinion writing | W.4.1 / W.5.1 | 4.CW.7 / 5.CW.7 |
| Informative writing | W.4.2 / W.5.2 | 4.CW.8 / 5.CW.8 |
| Narrative writing | W.4.3 / W.5.3 | 4.CW.9 / 5.CW.9 |
| Grammar and usage | L.4.1 / L.5.1 | 4.CW.2, 4.CW.4 / 5.CW.2, 5.CW.4 |
| Capitalization, punctuation, spelling | L.4.2 / L.5.2 | 4.CW.3 / 5.CW.3 |

## How it runs

The page is published as a Claude artifact and uses these artifact capabilities:

- `sample` asks Claude to grade the essay. If it isn't available, a simpler built-in checker runs instead.
- `downloads` saves the PDF report, which is built with jsPDF from cdnjs.
- `db` and `user` store each student's notes and drafts privately under `data/users/<id>/`, and store turn-ins under `submissions/<id>`, which only the owner and editors can read.

Students need Contributor access to turn in work online. Anyone else can copy a turn-in code that the teacher pastes into the Teacher tab.
