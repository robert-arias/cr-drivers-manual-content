# CLAUDE.md

Spanish Markdown transcription of Costa Rica's *Manual para aspirante a conductor de
automóvil* (COSEVI/MOPT), plus practice questions. It is the content of the study site
[cr-drivers-manual-web](https://github.com/robert-arias/cr-drivers-manual-web), which imports
it; nothing here is built or run on its own. `README.md` (in Spanish) describes the layout,
the Markdown conventions and the known gaps of the transcription. Read it first.

## Layout

- `MD/<NN-chapter>/<NN-section>.md`: one folder per chapter, one file per section, in the
  book's reading order. Each file starts with a `# Title`. `MD/00-preliminares/` is not
  published, and neither is each chapter's `00-introduccion-y-objetivos.md`: the site only
  takes the chapter's blurb from the first sentence under its `## Introducción`.
- `questions/<NN-chapter>.json`: the practice questions of one chapter, in the site's format.
- `README.md`: its chapter table (`` | `MD/NN-folder/` | NN · Title | … ``) is where the site
  takes each chapter's title from, so keep that format.
- Pushing to `main` (changes to `MD/`, `questions/` or `README.md`) makes
  `.github/workflows/notify-site.yml` ask the site to rebuild and redeploy.

## The book text

- The text is a faithful transcription: don't paraphrase, summarize or "improve" it. Fix only
  real transcription errors or misprints. The scanned PDF is not in the repository; ask the
  user when a correction needs the original.
- Sign legends stay as printed: uppercase, without accents (`UNA VIA`, `VELOCIDAD MAXIMA`).
- Follow the conventions in the README (`> [Imagen]`, notes between `---` lines, `<br>` in
  table cells).

## Tags for the site

They change what the site shows, never the book text. After adding or moving tags, check that
stripping all `<Keep>`/`<Ignore>` tags gives back exactly the text in `HEAD`.

- `<Keep>…</Keep>`: the essential part, all that stays visible in the site's *Resumen* mode.
  The goal is understanding, not memorizing: keep definitions, rules, numbers and other
  technical facts, and drop commentary and repetition. Tags are inline only, inside one
  paragraph or one list item (a whole paragraph or item is fine), never around several
  blocks, and never nested. `<Keep short="…">` shows a shorter wording in *Resumen* instead of
  the original; leave punctuation that sits outside the tag out of `short`.
- `<Ignore>…</Ignore>`: not published. Inline for the numbering in titles
  (`## <Ignore>4. </Ignore>Intersecciones`); as a block (each tag alone on its line, with
  blank lines around) for learning activities and for each chapter's whole
  `…-palabras-clave-y-autoevaluacion.md` file. An unpaired tag fails the import.

## Section titles are what questions point at

The site makes one reader section per section file, titled with its `# Title` (without
anything in `<Ignore>`). A file longer than 175 lines (after `<Ignore>` content is removed)
with two or more `##` headings is split instead: each `##` becomes its own section. So
renaming a heading, or making a file cross that size, can change the section titles, and a
question's `src` must match one of them exactly. Check the questions after such a change.

## Questions

- Shape: `{ "chapter": "<NN-chapter>", "questions": [ { "id", "q", "options": [{ "id",
  "text" }], "answer", "why", "src", "d", "tags" } ] }`, with `chapter` equal to the file name.
- `id` is `<NN>-<NNN>` (e.g. `04-031`). Never renumber or reuse one, including the ids of
  deleted questions; the site stores progress by id.
- Four options `a`–`d`, exactly one correct, the correct letter spread evenly. Distractors are
  plausible (a nearby number, the rule for another case), with no "all/none of the above".
- Every answer must be stated in the chapter's **published** text: not from outside knowledge,
  and not from anything inside `<Ignore>`. `why` gives the rule or fact as the manual does.
- `src` is the title of the section that holds the answer, copied exactly (accents included).
- `d`: 1 easy (recall), 2 medium (apply a rule), 3 hard. Aim for about 30/40/30 %. Hard
  questions are hard because of the wording, like the real exam: negations ("¿Cuál NO…?"),
  options that differ by one word or number, a rule applied to the wrong kind of driver, and
  worked cases with the manual's numbers ("Una persona con licencia de menos de 3 años
  conduce con 0,30 g…").
- Neutral Spanish register (third person or impersonal), no tú/vos/usted mixing.

## Checking changes

There is no tooling here. Check through the site, cloned next to this repository:

```bash
cd ../cr-drivers-manual-web
npm run content:import   # fails on unpaired <Ignore>, bad JSON or a chapter/file mismatch
npm test                 # includes: every question's src matches a section title
npm run build            # the MDX renders
```

## Git

Work on `main`, and only create a branch when the user asks for one. Commit only when asked,
and don't push unless asked.
