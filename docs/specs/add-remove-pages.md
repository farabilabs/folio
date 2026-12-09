# Spec: Add and remove pages

Status: proposed · Owner: unassigned · Platforms: Windows, macOS, Linux and the browser build
Related: [merge-pdfs.md](merge-pdfs.md) (uses the same page assembly code)

## Problem

Folio can reorder pages and export selected pages as a new PDF, but it can't delete a page from a document or add
one (a blank page, or pages from another PDF).

## What exists today

- **Reorder mode** in the sidebar (`src/Sidebar.tsx`, "Reorder pages"): a draft order `pageDraft.order: number[]`
  (`src/App.tsx`), saved as a "(reordered)" copy that can then be opened.
- **Page copying:** `copyPdfPages()` in `src/pdf.ts` uses pdf.js `extractPages`, after first saving a snapshot when
  there are form edits. `currentBytes()` in `App.tsx` adds annotations before copying, so highlights and drawings move
  with their pages.
- **Selecting several pages** in the Pages tab (Ctrl/⌘-click, Shift-click) and a right-click menu
  (`PageExportMenu`) with "Export selected pages".
- **Version history** records `{ kind: "pages", order }` through `changesForCopy()`.
- `pdf-lib` is already bundled (`src/pdfImageEdit.ts`).

## Goals

1. Remove one or more pages.
2. Insert a blank page before or after any page, sized like its neighbor.
3. Insert pages from another PDF (all of them or a range) at any position.
4. Combine all of this with reordering in one draft, with undo, saved as a new copy like reordering today. The
   original file is never overwritten.

## Not in scope

- Duplicating, rotating individual pages permanently, or cropping (possible follow-ups using the same model).
- Inserting images or Word files as pages (Word could use the existing conversion later).

## User experience

- **"Reorder pages" becomes "Organize pages"** in the sidebar. The mode keeps drag-and-drop and position entry, and
  adds a toolbar at the top of the sidebar: **Insert blank page**, **Insert from PDF…**, **Remove**, **Undo**,
  **Redo**.
- **Remove:** select thumbnails, then press **Remove**, `Delete`, or choose **Remove pages** from the right-click menu
  (which also appears in the normal Pages tab, where it opens Organize mode with that change applied). A
  document must keep at least one page; Remove is disabled when every page is selected.
- **Insert blank page:** inserts after the selected page (or after the current page when none is selected). The
  right-click menu also offers **Insert blank page before / after**.
- **Insert from PDF…:** a file picker (or drop a PDF onto the thumbnails, between two pages, to insert there). A small
  dialog asks for **All pages** or a **range** (`1-3, 7`), and before/after which page. Password-protected files ask
  for the password first.
- **Inserted pages are marked** in the thumbnails with a small badge ("New" for blank, the source file name on hover
  for inserted pages), so the draft is easy to review before saving.
- **Saving:** **Save organized copy** saves "Name (edited).pdf" and offers **Open organized copy**, like reorder does
  now. Leaving the mode with unsaved changes asks to discard them, as now.
- Page numbers in the toolbar follow the draft while in Organize mode.

## Design

### Page model

Replace `order: number[]` with a list of slots:

```ts
type PageSlot =
  | { kind: "page"; page: number }                          // a page of this document (1-based)
  | { kind: "blank"; width: number; height: number }        // PDF points
  | { kind: "insert"; source: string; page: number };       // a page from an inserted file, by source id

interface PageDraft {
  slots: PageSlot[];
  sources: Map<string, { name: string; bytes: Uint8Array; password?: string }>;
  history: PageSlot[][];  // undo stack; redo is a second stack
}
```

`order` (only `kind: "page"`, no gaps) remains a special case, so the existing reorder code and version history keep
working during the change.

### Building the PDF: `src/pageAssembly.ts` (new, shared with merging)

`assemblePages(parts, signal): Promise<Uint8Array>`, where each part is a document's bytes (with any annotations
already added by `currentBytes()`) plus the list of its pages in output order.

- **First choice:** pdf.js `extractPages` with several entries (`{ document: Uint8Array | null, includePages,
  pageIndices }`), which `copyPdfPages()` already uses with one. First check in the installed `pdfjs-dist` version
  that several documents work, what happens to forms, links, and the outline, and how it handles encrypted inputs.
- **Fallback:** `pdf-lib`'s `PDFDocument.copyPages`, already a dependency. It is slower on large files and drops the
  outline, so use it only if pdf.js can't do the job.
- **Blank pages:** a one-page PDF made with `pdf-lib` at the neighboring page's size (`page.view` from pdf.js),
  passed in as one more part.
- Annotations on removed pages are dropped with their pages. Links that pointed to a removed page become inactive.

### Version history

Add change kinds alongside `{ kind: "pages", order }`:
`{ kind: "pagesRemoved", pages: number[] }`, `{ kind: "pagesInserted", count, from?: string, at: number }`. The
history panel shows "Removed pages 3, 5", "Inserted a blank page after page 4", "Inserted 6 pages from Report.pdf".

### Local data after saving

The organized copy is a new document, as reordered copies are today. Its annotations are already part of the
saved PDF. Bookmarks (Folio's own) on removed pages are not carried over.

## Work plan

1. Check pdf.js `extractPages` with several documents and blank-page input; write `src/pageAssembly.ts` with
   `copyPdfPages()` moved onto it (no visible change).
2. Change the draft from `order` to `slots` with undo/redo; rename the mode to Organize pages.
3. Remove pages (button, `Delete`, right-click menu).
4. Insert blank page.
5. Insert from PDF (picker, range dialog, drop between thumbnails, password prompt).
6. Version history entries, README section, keyboard help (`?`).

## Testing

- Extend `npm run smoke`: open the sample, remove page 2, insert a blank page at the end, insert page 1 of a second
  test PDF at the start, save, open the copy, and check the page count and the text of each page.
- Cases: removing every page but one; a document with highlights on a removed page and on a kept page; an encrypted
  inserted file; a document with form fields; a 10,000-page document (stay within Folio's 300 MiB / 10,000 page
  limits and show a clear message past them).
- Check on Windows, macOS, and Linux (CI already runs the smoke test on all three).

## Open questions

1. Should saving offer to replace the original file, now that this is real editing? Proposed: no, keep "save a
   copy" for now, as with every other edit in Folio.
2. Blank page size when inserting between pages of different sizes: the page before it (proposed) or always A4/Letter
   by system locale?
