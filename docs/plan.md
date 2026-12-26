# Plan for the first version of Citations

Nothing below is implemented yet. The plan targets plugin API 1, so it uses only
what the [plugin SDK](https://github.com/denote-io/denote-plugin-sdk) offers
today: commands without arguments, a plain-text sidebar view, note events that
carry a path without content, reads and writes of existing notes while a command
runs, HTTPS requests to declared hosts, and declared executables.

"Current note" means the note opened or edited last, tracked as in
[denote-templates](https://github.com/denote-io/denote-templates/blob/main/src/currentNote.ts).
Command titles read `Citations: <action>`, and results go to the sidebar view.
Whatever turns out to be impossible is dropped and listed in the README with the
host capability it needs. Tests use invented data.

## Specification

BibTeX library: a `.bib` file in the vault (setting `bibliographyFile`,
default `references.bib`). Write the BibTeX parser in the plugin: entries with
braced, quoted, numeric, and macro values with `#`, `@string`, skipped
`@comment` and `@preamble`, nested braces, common LaTeX accents to Unicode,
author lists split on ` and ` in both name orders; a broken entry is reported
with its line and skipped.

Citations in notes (Pandoc syntax): `[@key]`, `[@key, p. 12]`, `[@a; @b]`,
`[-@key]`, in-text `@key`. Skip code, email addresses, frontmatter.

Commands:
1. check the citations of the current note: cited entries, unknown keys with
   lines, problems in the `.bib` file.
2. update the references of the current note: managed block at the end
   (`<!-- citations:begin -->`, `## References`, entries,
   `<!-- citations:end -->`); setting `style`: `author-date` or `numeric`;
   idempotent; removed when no citation remains.
3. resolve citation searches in the current note: `[@?words]` becomes
   `[@key]` when exactly one entry matches every word (key, author, title,
   year); ambiguous and unmatched ones are listed with candidates.
4. copy the cited entries as BibTeX (for a LaTeX project).
5. copy the current note with LaTeX citations: `[@a; @b]` to `\cite{a,b}`,
   `[@a, p. 3]` to `\cite[p. 3]{a}`, `@a` to `\textcite{a}`, without the
   references block.
6. import the Zotero library into the bibliography file:
   `GET https://api.zotero.org/users/<id>/items?format=bibtex&limit=100&start=N`
   (or `/groups/<id>/`), headers `Zotero-API-Key` and `Zotero-API-Version: 3`,
   pages until one is empty, at most 2,000 items; written between
   `% zotero:begin` and `% zotero:end` in the file, leaving other entries
   untouched. The file must exist: the error says to create it.

Settings: `bibliographyFile`, `style`, `zoteroLibraryType` (select user or
group), `zoteroLibraryId`, `zoteroApiKey` (sensitive).
Permissions: commands, sidebar, note-events, workspace-write, clipboard-write,
network (`api.zotero.org`).
Not yet possible: a citation picker while typing, rendered citations in the
preview, the Zotero local API on `http://localhost:23119` (HTTPS only),
direct hand-off to the LaTeX Editor (check [its README](https://github.com/mbianchidev/latex-editor);
the clipboard is the bridge).
