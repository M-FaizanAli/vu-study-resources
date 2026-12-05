# VU Study Resources

Curated study-resource links for the **VU Study Tools** Chrome extension
(handouts, past papers, short lectures for Virtual University courses).

## How it works
The extension reads `resources.json` from this repo (raw URL) once a day and
merges curated links with its built-in per-course search links. Edit
`resources.json` here and every extension install picks it up within 24 hours
(or instantly via Options → Refresh resources now).

## Adding a course
Add an entry under `courses` keyed by course code:

```json
"CS201": {
  "courseTitle": "Introduction to Programming",
  "handouts": [{ "title": "CS201 handouts (PDF)", "url": "https://…" }],
  "pastPapers": [{ "title": "CS201 midterm past papers", "url": "https://…" }],
  "shortLectures": [{ "title": "CS201 short lectures playlist", "url": "https://…" }],
  "notes": "Optional short note shown in the extension."
}
```

Courses not listed still get automatic search links in the extension.

## Rules
- Link only to material you have the right to share (official VU handouts,
  public lectures, your own notes). No leaked exam content.
- Keep titles short and specific.

Maintained by Muhammad (SolidAtoms) with Moz.
