# Spec: Merge PDFs

Status: proposed · Owner: unassigned · Platforms: Windows, macOS, Linux and the browser build
Depends on: `src/pageAssembly.ts` from [add-remove-pages.md](add-remove-pages.md) (step 1 there)

## Problem

People often need to combine several PDFs (a report and its appendices, scanned pages, signed forms) into one file.
Folio can open several documents in tabs, but can't combine them.

## Goals

1. Combine two or more PDFs into one new PDF, in an order the user chooses.
2. Optionally take only some pages from each file.
3. Keep each document's highlights, notes, drawings, text boxes, and signatures, as **Save a copy** does.
4. Open the result as a new tab, ready to read or save, without changing any original file.

## Not in scope

- Merging Word files or webpages directly (users can open them first, which converts them, then merge the tabs).
- Interleaving pages (for example, front and back scans). Possible later as an option in the same dialog.
- Combining notes and AI conversations; the merged file is a new document.

## User experience

- **Ways in:**
  - **More → Combine PDFs…** (`Ctrl+Shift+M`), with all open tabs listed, the current one first.
  - Right-click a tab → **Combine with other tabs…**.
  - On the home screen: **Combine PDFs…** next to Open, which starts with a file picker (multiple selection).
  - Dropping several PDFs while holding `Alt` (⌥) opens the dialog with them, instead of opening one tab each.
- **The Combine dialog:**
  - A list of files, each with a thumbnail, name, and page count. Drag to reorder, or use the up/down buttons
    (keyboard accessible). **Add files…** and a remove button on each row.
  - Each row has **All pages** or a page range field (`1-3, 7`), checked as you type.
  - A total page count and an output name field, "Combined.pdf" by default (or "First name + 2 more.pdf").
  - **Combine** builds the file, shows progress for large inputs, and can be cancelled.
- **Result:** the combined PDF opens in a new tab, marked as unsaved, so the usual **Save a copy** saves it. It has a
  numbered outline with one entry per source file (if the PDF engine allows it, see Design).
- **Problems are shown before combining:** password-protected files ask for their password in the row, a file over
  the limits shows why, and Combine is disabled until every row is valid. The result must stay within Folio's 300 MiB
  and 10,000 page limits.

## Design

- **Collecting the inputs:** for an open tab, use `currentBytes()` from `src/App.tsx`, which includes annotations
  and form edits, exactly as **Save a copy** does. For a file added from the picker, read its bytes directly.
- **Building:** `assemblePages()` from `src/pageAssembly.ts` with one part per file, each with its selected pages.
  This is the same code that inserts pages from another PDF, so merging is a thin layer of interface on top of it.
- **Outline:** if pdf.js `extractPages` keeps outlines, add one top-level entry per source file pointing to its first
  page, with the file's own outline beneath it. If it doesn't, add the per-file entries afterwards with `pdf-lib`
  (already a dependency). The check is part of step 1 in the add/remove pages spec.
- **Work off the main thread** where the engine allows it, so the window stays responsive for large files. Use an
  `AbortSignal` for Cancel, as `copyPdfPages()` already does.
- **Opening the result:** `openBytes()` with the new name, as reordered copies are opened today. Record a version
  history entry `{ kind: "merged", sources: [{ name, pages }] }` when the copy is saved.
- **Desktop and browser:** nothing here needs the main process, so it works in the browser build too.

## Work plan

1. (Shared) `src/pageAssembly.ts`, from the add/remove pages spec.
2. Combine dialog: file list, reordering, page ranges, validation, password rows.
3. Entry points: More menu, tab right-click, home screen, `Alt`+drop, shortcut in keyboard help (`?`) and README.
4. Outline entries per source file.
5. Progress and Cancel for large merges.

## Testing

- Extend `npm run smoke`: open two test PDFs in tabs, highlight a passage in the second, combine them, and check the
  page count, page order, page text, and that the highlight is in the result.
- Cases: a password-protected input, page ranges with gaps and out-of-range numbers, merging a file with itself,
  mixed page sizes and rotations, inputs whose total exceeds 10,000 pages, Cancel during a large merge.
- CI runs the smoke test on Windows, macOS, and Linux.

## Open questions

1. Should the result also be saved automatically beside the first file (as Word conversions are), or only when the
   user chooses Save a copy? Proposed: only on Save a copy.
2. Is `Ctrl+Shift+M` free on all three platforms and not taken by an assistive tool?
