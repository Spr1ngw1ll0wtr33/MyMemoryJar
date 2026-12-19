# Memory Jar v24: phone test results, 19/12/2026

Pull request #1 merged at 4:01 pm on 19/12/2026. GitHub Pages published it (live `sw.js` showed `memory-jar-v24`).

## Part B results (Kathryn's Samsung phone)

- Steps 1 to 35: all passed.
  - Date box shows dd/mm/yyyy. The list is oldest first.
  - A future date is refused by the app with a message.
  - The PDF is correct: oldest first, with the photo.
  - The Load test used a real November jar file, so old-format files load on the phone.
- Step 36 (Boundaries): not applicable. Kathryn has uninstalled Boundaries. Garden Diary and Memory Jar were unaffected.
- Steps 37 and 38 (tidy-up): Kathryn loaded her November thoughts, then pressed Download my thoughts. November is now the spare, and the list starts empty. She is re-entering December herself.

## Manifest identity (brief item 4.9): done in v25

`chrome://webapks` on the phone (19/12/2026, 4:36 pm) showed:

| App | Manifest Id |
|---|---|
| Memory Jar | `https://spr1ngw1ll0wtr33.github.io/MyMemoryJar/` |
| My Garden Diary | `https://spr1ngw1ll0wtr33.github.io/MyGardenDiary/` |
| Tile and Error | `https://spr1ngw1ll0wtr33.github.io/TileAndError/` |
| MyBin | `https://spr1ngw1ll0wtr33.github.io/MyBin/` |

- Every app has its own identity, so there is no clash.
- Memory Jar's identity matched exactly, so `"id": "/MyMemoryJar/"` was added to `manifest.json`.
- `sw.js` CACHE was raised to `memory-jar-v25`, so phones fetch the new manifest.
- Garden Diary's identity (`/MyGardenDiary/`) is recorded here for the January job.

## Next

- Garden Diary change, planned for early January 2027, once December's Download my thoughts is done.
