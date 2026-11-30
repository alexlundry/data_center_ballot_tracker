# After the election: what still needs you (updated Nov 30, 2026)

Updated 1:45 pm ET Nov 30. All 47 Nov 3 measures have complete counts and **46 are marked final**. **34 now show the county's official or certified count**, the 8 Maine towns show the town's own count (Maine towns count every ballot on election night), and 5 still rest on an unofficial count because the official one isn't online or can't be read. The certified counts moved 31 races by a few votes each; no race changed sides, and Restrict still won 46 of 47. What's left:

1. **Get the last 5 official counts** (section 1). Each needs a call or a look in an ordinary browser. Once Perry Village is marked final, the headline changes from "Complete counts" to "Final results" on its own (section 2).

## How to enter a race in the sheet

Use the `manual_results` tab of the [Google Sheet](https://docs.google.com/spreadsheets/d/1jma2RqwyFNB8dP23f0nM4LCRti54uBJBoqEIktR9fRs/edit), on the race's row:

- Type `yes_votes` and `no_votes` exactly as the county or town labels them. Never flip them; the dashboard works out restrict and allow.
- Fill `as_of`, `source_url` and `entered_by`, plus the precincts if given, and say in `note` which official document the count comes from.
- `override` is already TRUE on every row, so your numbers replace the feed. Every Nov 3 row except Perry Village is now pinned in the sheet.
- Set `status = final`. A status takes effect only on a row with YES and NO numbers.
- To publish: GitHub's results job stopped running on Nov 13, so do one pass on the Mac: `git pull --rebase`, `Rscript R/fetch_results.R`, then commit and push `site/data/results.json`, `site/data/results.csv` and `data/history.csv` with the message `results <UTC time>`.

## 1. The last 5 official counts

| Race | On the page now | Why it isn't official yet |
|---|---|---|
| Oregon OH (Lucas) | 4,994 to 3,235, final (election night) | Lucas's results site (lucascountyohiovotes.gov) shows scripts and the desktop app's browser a Cloudflare challenge, and its ENR files are still the Nov 4 unofficial ones. Open it in your own browser, or call the board |
| Perry Village OH (Lake) | 946 to 140, all precincts in, not final | Lake's results page lists no Nov 2026 official file (page last changed in June); `web1.pdf` is still the Nov 4 unofficial summary. Call the board, then type the official count with `status = final` |
| Ottawa KS (Franklin) | 2,882 to 1,129, final (confirmed by phone Nov 5) | Franklin County KS has posted only the election-night results graphic (`_6`) |
| Morgan County IL | 9,413 to 1,250, final (by phone Nov 4) | Nothing posted online; Illinois canvassed by Nov 24, so the clerk's office has the official count |
| El Dorado KS (Butler) | 3,019 to 1,201, final | The county's results page was updated 11:57 am Nov 10, after the canvass, but carries no official label. A call would confirm it is the canvassed count |

## 2. Page wording

Done Nov 30 (commit ed004a2). The page's wording now follows the data instead of calling every count unofficial:

- **Headline, share images and copied text:** "Unofficial results" while any count is open, "Complete counts" once every count is complete (now), "Final results" once every count is marked final. A race's own share image says "Final result" when that race is marked final.
- **Summary line:** says how many counts are marked final and that each source line names the county's official canvass where it has certified one.
- **Past tense once counting ends:** the overview chart's captions ("Restrict won / Allow won"), the Patterns title ("Which measures won") and its wording sentence. The Status filter's group is now "Complete".
- **Unchanged:** the Still out intro (it only shows open counts, which are unofficial), and simulation mode and election-night states, which keep their old wording.

## Done: 46 final

- **Official or certified counts (34):**
  - **Ohio (19):** Adams (Sprigg 332 to 301, Monroe Township 149 to 102, certified Nov 9), Defiance (3,866 to 2,112, certified Nov 12), Clinton (Wilmington parcels 1–4: 754 to 2,932, 739 to 2,935, 731 to 2,957, 748 to 2,933; Nov 16), Wyandot (Upper Sandusky 1,909 to 575, certified Nov 16), Huron (Monroeville 56 to 404, Nov 17), Miami (Piqua 4,118 to 2,066, certified Nov 17), Trumbull (Hubbard 2,653 to 810, Nov 18), Champaign (Urbana 3,020 to 887, Nov 19), Ashtabula (Conneaut 2,330 to 1,235, Nov 19), Franklin (Grove City 11,146 to 9,254, Nov 19), Licking (Pataskala 5,527 to 1,982 and Granville 2,055 to 434, Nov 23), Delaware (Sunbury 2,895 to 789, Nov 23), Butler (Trenton 3,594 to 927, board certified Nov 24), Pickaway (Ashville 339 to 1,504, Nov 25).
  - **Illinois (6):** Bloomington 22,119 to 6,376 (Nov 17); Madison County's Chouteau 365 to 1,824, Granite City 1,961 to 5,714, Nameoki 604 to 2,130 and Venice 313 to 986 (Nov 19); Joliet Township 3,883 to 14,599 (Will, Nov 24). All Clarity pages now read "Official Results".
  - **Elsewhere (9):** Emporia 4,448 to 2,953 and Americus 278 to 127 (Lyon KS "Official Final", Nov 12); Janesville 16,779 to 9,932 (Rock WI official, Nov 13); Boulder City 2,165 to 5,227 (Clark NV official; the city canvassed Nov 13); Downe 63 to 430 (Cumberland NJ official, Nov 17); Belvidere 737 to 245 (Warren NJ official, Nov 17); Edgewater 7,884 to 2,328 (Volusia FL official, Nov 24); Harwood 105 to 326 (North Dakota official, Nov 27); Alhambra 19,162 to 3,675 (LA County's final update Nov 27; LA certified).
- **Maine town counts (8):** North Berwick, Peru, Wells, Wiscasset, Brownfield, Eliot, Freedom and Sabattus.
- **Final on the county's last unofficial count (4):** Oregon, Ottawa, Morgan County and El Dorado (section 1).

**One count went down at the canvass.** Franklin County's official Grove City count is 171 YES and 157 NO lower than election night (11,317 to 9,411); both the printed report (3:55 pm Nov 19) and the board's precinct export agree, and the share stays 54.6%. Every other change added votes.

Each row's `note` cites its official document. Defiance, Miami and Wyandot posted scans with no text; Claude read them page by page.

## Feeds behind the hand entries

The loop can now read the county's own source for four hand-entered races (Nov 4), each checked against the live site and matching the sheet:

| Race | Source | Reads |
|---|---|---|
| Sunbury | Delaware's NIST results feed (new `nist_json` reader) | 2,809 to 763, 6 of 6 precincts |
| El Dorado | Butler County KS's livevoterturnout page (`ohio_enr`) | 2,972 to 1,183, no precinct count (6 more Yes at 1:39 pm CST Nov 4; the sheet now has the new count) |
| Hubbard | Trumbull's `pdfs/Election Summary.pdf`, a fixed file it overwrites | 2,622 to 802, no precinct count |
| Ottawa | The newest "2026-General" sheet linked from Franklin County KS's home page (the PDF reader's new `inline` option) | 2,882 to 1,129, no precinct count |

A sheet row with numbers wins, so the feeds take over only when you clear a row. Sunbury could be cleared any time: its feed reports every precinct, so it stays complete. The other three report no precincts and would show as partly counted, so keep their rows (and their finals) until the canvass, then clear them or retype the certified count.

## If something goes wrong

- **A race stops updating:** check the county page, then save its file to the drop folder or type the numbers into the sheet.
- **A count looks wrong:** type the county's numbers into the sheet. Your numbers win until you clear them.
- **Clarity errors (Illinois and Downe):** the loop keeps each race's last numbers and catches up when Clarity answers.
- **Direct county files misbehave:** stop the loop with Ctrl-C in its terminal, then restart it with `DCBT_DIRECT=0 Rscript R/watch.R 120`. It goes back to reading only the drop folder.
- **The loop stops, or you want it back:** restart it with `caffeinate -i Rscript R/watch.R 120` from the repo folder.
