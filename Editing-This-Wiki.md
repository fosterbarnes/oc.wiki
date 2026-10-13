How this wiki is laid out, so pages stay easy to find and consistent.

The wiki is the source of truth for how oc works for users. The
[README](https://github.com/fosterbarnes/oc#readme) is the short pitch and links here; when a
feature changes, update its wiki page. How the code works lives in the repo (`FORK.md`,
`AGENTS.md`), not here.

## Layout

- `Home.md` is the landing page: what oc is, a quick start, and a "find a topic" table.
- `_Sidebar.md` is the navigation shown on every page. `_Footer.md` is the link bar at the bottom.
- Every other file is one page. The file name is the page title: `Claude-Code.md` shows as
  "Claude Code". Do not repeat the title as a `#` heading at the top of the page.

## Adding a page

1. Create `Page-Name.md` with a one-line summary as the first line.
2. Add it to `_Sidebar.md` under the right group.
3. If a reader would look for it from the start, add a row to the "Find a topic" table in `Home.md`.

## Writing rules

- One topic per page. Use `##` headings for sections; GitHub lists them under the page in the
  sidebar.
- Link to other pages with `[text](Page-Name)` and to a section with `[text](Page-Name#section)`.
  Link to repo files with full GitHub URLs.
- Describe one setting in one place and link to it from elsewhere.
- Mark features that are still being polished with **(beta)**.
- Use `> [!NOTE]`, `> [!WARNING]`, or `> [!CAUTION]` for things the reader must not miss.
- Plain English, short sentences, no em dashes.
- Key tables in [docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md)
  are generated from source; link to them instead of copying them here.

## Editing

Clone `https://github.com/fosterbarnes/oc.wiki.git`, edit, commit, and push. Edits in the browser
work too. Only collaborators can edit.
