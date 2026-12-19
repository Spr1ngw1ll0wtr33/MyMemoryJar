# Memory Jar v24 — phone test checklist and sign-off

**Date:** 19/12/2026
**Change:** your thoughts are now kept in the app. Files are spare copies.

---

## Part A — Sign-off (in plain English)

### What it does
- Every thought you add, edit or delete is stored in the app straight away.
- Save makes a copy in Downloads. It no longer empties the app.
- Exit makes a spare copy in Downloads, but only if something has changed since the last copy. If you have typed a thought but not pressed Add, it asks first.
- Download my thoughts makes the PDF, the story file and a jar file. The list then starts afresh. The month you just downloaded is kept in the app as "the spare".
- Download last month again makes the spare's three files again. It only shows while a spare exists.
- If Download my thoughts would remove an existing spare, it asks first and says which thoughts it would remove.
- Load my jar asks first and says what it will replace. Before replacing, it saves a copy of what was there to Downloads (named `...before-load...`). Loading that copy puts things back.
- Each thought has a date box. It starts on today; you can pick an earlier day. Future days are refused.
- The list, PDF, story file and jar file are all in date order. The "a month has passed" reminder counts from the earliest date.
- The Restore / Discard question has gone.

### Security
- The app makes no connections to the internet. Nothing is sent anywhere.
- Thoughts are kept in the app's own store, named `my-memory-jar`. Garden Diary and Boundaries keep theirs under different names, and this change does not touch them.
- The offline clean-up still removes only Memory Jar's own old copies.
- When a jar file is loaded, only the parts the app uses are kept, and photos must be real pictures. A damaged or wrong file is refused and nothing changes.

### What was tested (on a computer, in a test copy of Chrome)
All 11 tests in the brief passed (45 separate checks), including use offline, loading an old jar file, and checking that Garden Diary's and Boundaries' data were left alone.

Storage: 120 thoughts, each with a large photo, took about 31 MB. Your real photos are smaller. Phones usually allow apps several gigabytes, so space should not be a problem.

### Limits
- The app's copy is safe from a deleted file or a wrong tap. It is **not** safe from losing or breaking the phone. The Exit and Download files cover that.
- I could not test on a Samsung phone itself. Part B below does that.
- On the computer the date box showed the American order (12/19/2026). That is only because the test browser was set up as American. On your phone it should show 19/12/2026. Step 6 checks this.

---

## Part B — Test on your phone

Do one action per line, in order. Tick each box as you go.

### Getting the new version
1. [ ] Open **Memory Jar** from O'launcher.
2. [ ] Press **Exit**.
3. [ ] Open **Memory Jar** again. If the Restore / Discard question still appears, Exit and open it once more.
4. [ ] Check there is a **Date of this thought** box above the writing box. If there is, you have the new version.

### Everyday use
5. [ ] Write "Test one" and press **Add to jar**.
6. [ ] Check the date box showed today's date as dd/mm/yyyy.
7. [ ] Press **Attach a photo** and choose any photo.
8. [ ] Write "Test two" and press **Add to jar**.
9. [ ] Press **Save**. A jar file goes to Downloads.
10. [ ] Delete that jar file from Downloads (My Files → Downloads).
11. [ ] Open Memory Jar again. Both test thoughts should still be there, with no question asked.

### Exit
12. [ ] Press **Exit**. The app should say it is closed. No file should appear, because nothing changed since Save.
13. [ ] Open Memory Jar. Write "Test three" and press **Add to jar**.
14. [ ] Press **Exit**. The closed screen should say a spare copy was saved. Check Downloads for a file whose name ends in the time, for example `-1530.json`.
15. [ ] Open Memory Jar again. All three test thoughts are there.

### Dates
16. [ ] Write "Test four". In the date box, choose a day last week. Press **Add to jar**.
17. [ ] Check "Test four" is at the top of the list with last week's date.
18. [ ] Try to pick tomorrow in the date box. The phone should not let you, or the app should say no.
19. [ ] Tap "Test one", press **Edit**, change the words only, and press **Save edit**. Its date should not change.
20. [ ] Tap "Test one", press **Edit**, change the date only, and press **Save edit**. It should move to its new place in the list.

### Month end
21. [ ] Press **Download my thoughts**. You should get a PDF, a story file and a jar file. If Chrome asks to allow several downloads, press **Allow**.
22. [ ] Check the list is now empty, and **Download last month again** has appeared.
23. [ ] Delete those three files from Downloads.
24. [ ] Press **Download last month again**. The three files come back.
25. [ ] Write "Test five" and press **Add to jar**.
26. [ ] Press **Download my thoughts**. The app should ask before removing last month's spare, and say which dates.
27. [ ] Press **No, go back**. Nothing should change.

### Load
28. [ ] Press **Load my jar** and pick one of your older jar files (from before 28/11/2026).
29. [ ] The app should ask first and say what it will replace. Press **Yes, load it**.
30. [ ] Check the older thoughts appear, and a file with `before-load` in its name is in Downloads.
31. [ ] Press **Load my jar** and pick that `before-load` file. Press **Yes, load it**. "Test five" should be back.

### Offline
32. [ ] Turn on aeroplane mode.
33. [ ] Open Memory Jar. Your thoughts should be there. Add one, then press **Exit**.
34. [ ] Turn aeroplane mode off.

### Your other apps
35. [ ] Open **Garden Diary**. Your entries should all be there.
36. [ ] Open **Boundaries**. Your entries should all be there.

### Tidy up
37. [ ] In Memory Jar, delete the test thoughts one at a time (tap → **Delete** → **Yes, delete it**).
38. [ ] Delete the test files from Downloads.

The test spare stays in the app until your first real Download my thoughts. When it asks to remove it, say **Yes**.

**Never** clear Chrome's "site data" or "cookies and site data": it would wipe every app's entries. "Cached images and files" alone is safe.
