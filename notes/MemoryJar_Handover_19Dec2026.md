# Memory Jar — handover summary, 19/12/2026, 4:00 pm

**For:** a new Claude Code chat working on the `Spr1ngw1ll0wtr33/MyMemoryJar` repository.
**Read first:** `CLAUDE.md` in the repository, then this summary. The original brief is `MemoryJar_CodeBrief_KeepInApp_19Dec2026.md` (Kathryn has it).

## Where things stand

**The build is finished and waiting to be published.** Nothing more needs coding unless the phone test finds a problem.

- The code is on GitHub, on the branch `claude/project-thread-qzu8dw`, in **pull request #1**: https://github.com/Spr1ngw1ll0wtr33/MyMemoryJar/pull/1
- It is **not merged yet**, so the live app is still the old version (v22c / cache v23).
- Kathryn's app on her phone is **empty**: she has no thoughts in it, so nothing needs moving across.
- These notes and the two documents below are also saved in the repository, in the `notes/` folder of that branch, so deleting the Claude project loses nothing.

## Next steps, in order

1. **Kathryn merges pull request #1.** She is not technical, so give her the click-by-click steps in `notes/How_to_publish_Memory_Jar_v24.md`, one at a time, and keep them readable (she found narrow side panels hard to read).
2. Wait about 5 minutes for GitHub Pages to publish.
3. **Kathryn tests on her phone** using `notes/MemoryJar_v24_TestChecklist.md`, Part B (38 steps). Fix anything that fails.
4. **Manifest identity (brief item 4.9), still open.** The manifest has no explicit `id`, and this change leaves it alone. Ask Kathryn for a screenshot of `chrome://webapks` on her phone. Add `"id": "/MyMemoryJar/"` only if the Manifest Id shown matches exactly.
5. **Afterwards: Garden Diary.** A separate job, using Kathryn's brief `GardenDiary_CodeBrief_SparePeriod_19Dec2026.md`, started only once Memory Jar is signed off. The `MyGardenDiary` repository will need adding to that chat.

## What was agreed with Kathryn

- The plan in the brief, with two choices settled (she chose A for both):
  - **Exit** saves a spare jar file only if something has changed since the last file.
  - **Load my jar** asks first, then downloads a copy of what it is about to replace (named `...before-load...`). Loading that copy undoes a wrong load.
- **Gap found in the brief:** it said to press Save on the old version before updating. But the old Save empties the app, so the move-across would find nothing. It doesn't matter now, because her app is empty. The move-across is still built in.

## What was built (v24)

- Thoughts are stored in IndexedDB `my-memory-jar`, with stores `current`, `spare` and `meta` (`changedSinceFile`, `spareInfo`). Persistent storage is requested.
- A one-time move from the old localStorage key `memoryjar_entries`. The old key is removed only after the moved thoughts are read back and checked.
- **Save:** downloads a jar file and no longer empties the app.
- **Exit:** saves a jar file only if something changed. If a thought has been typed but not added, it shows **Add it, then exit** / **Go back**.
- **Download my thoughts:** makes the PDF, the story `.md` and the jar file. The period then moves to `spare` in one transaction, and the list starts afresh. If a spare already exists, it asks first and names it by date range.
- **Download last month again** (a new button, shown only while a spare exists): remakes the spare's three files.
- **Load my jar:** asks first and says how many thoughts it will replace. The spare is never touched. The file is checked: only the known fields are kept, and photos must be `data:image/`. A wrong file is refused with no change.
- **Date box** on Add and Edit. No future dates. Editing the text keeps the date; changing the date changes the day only.
- **Date order** everywhere: list, PDF, story file, jar file. The 30-day reminder uses the earliest date.
- The Restore / Discard prompt is removed. `sw.js` CACHE is raised to `memory-jar-v24`, and clean-up still deletes only `memory-jar-` caches.
- The jar file format is unchanged (`{entries, savedOn, version:"2.0"}`), so old files still load.

## Testing done

- 45 automated checks in headless Chromium cover all 11 of the brief's acceptance tests. All passed, including:
  - offline use
  - loading an old-format jar file
  - the move-across from the old version
  - Garden Diary's store, other apps' caches and Boundaries' data left untouched
- Size test: 120 thoughts, each with a worst-case 256 KB photo, used about 31 MB.

**Caveat:** the test browser showed the date box as 12/19/2026 because of its own American locale. On the phone it should show dd/mm/yyyy; checklist step 6 checks this.

## Working with Kathryn

- Not a developer. Numbered, plain-English, click-by-click steps, one action per line.
- British English, dd/mm/yyyy, 12-hour clock. Explain behaviour as "what you press, and what it does".
- One question at a time; give options with a recommendation.
- Never advise clearing Chrome "site data" or "cookies and site data". Clearing "cached images and files" only is safe.
