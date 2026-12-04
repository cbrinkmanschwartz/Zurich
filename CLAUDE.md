# Voth project: requests for troops in England, 1790s

Archive research by Caitlyn Brinkman-Schwartz for Prof. Hans-Joachim Voth (JV), UBS Center, University of Zurich. This is not a software project. The work is reading scanned Home Office papers and building a dataset from them, plus writing notes, reports and emails to JV.

## What JV wants
- **Priority:** civil **requests for troops** are about 10× more important than decisions to grant them. JV already has troop locations. Requests could become the project's core identification, i.e. the main data the paper's argument rests on.
- **Also in scope:**
  - **barracks** (requests to build them, or arguments about where to put them)
  - **corps founded, armed or expanded** (volunteer corps, militia, armed associations). Key quotes tie them to "suppress any Insurrections".
- **Geography:** England only. Wales (including Monmouthshire), Scotland and Ireland are cut entirely (CBS, 8 Nov 2026): don't log them or list them in coverage notes.
- **Responses** (HO 43, and notes on the letters themselves) are background, per JV. Bend's thesis shows HO 43 can also be used to *find* requests (see `notes/02_…`).
- **Workflow** ("broad funnel"):
  1. Look at each letter's topic. If in doubt, include it. Record the metadata and the key quote.
  2. Full transcription comes later. JV expects to use a vision-language model (VLM) for it.

## Files
| Path | What it is |
|---|---|
| `HO42_extraction_log.xlsx` | The main dataset (sheets listed below) |
| `notes/01_HO42_first_pass_and_email.md` | JV's brief, the series assessed, the early reading list |
| `notes/02_Bend_2018_HomeOffice_PhD.md` | Bend's thesis: how the Home Office handled letters, selection bias, data tables, new sources |

The spreadsheet's sheets:
- **Events:** only things someone has read in the original document.
- **Leads:** things cited in secondary sources (Gee, Bend, Wells) but not yet checked in the original.
- **Summary:** formulas only.
- **Legend:** definitions and coverage status.
- **Lookups:** dropdown lists and the dates each Home Secretary held office.

## Spreadsheet rules
- **Row IDs** (`HO42-0001`, …) are never reused. **Episode IDs** (`E01`, …) group letters about the same incident; count requests by episode, not by letter.
- **Dates:** `Date (ISO)` is TEXT in the form `YYYY-MM-DD`, because Excel can't hold dates before 1900. `Year`, `Home Secretary in office` and `In scope` are formulas; don't overwrite them.
- **Folios:** TNA's HO 42 PDFs were made from microfilm *before* the volumes were renumbered. Record the folio number stamped on the page in `Folio`, the PDF page number in `PDF page no.`, and set `Folio basis` accordingly.
- **"Civil power inadequate?":** Y means the *writer says* the constables or magistrates couldn't cope. It records the claim, not whether it was true.
- **Addressee:** check how the letter opens. "Your Grace" means Portland (Home Secretary from 11 Jul 1794). "Your Lordship" means someone else, so the letter was probably forwarded.
- **Episodes: 1 town = 1 incident (CBS, 10 Nov 2026).** Column 'Episode ID (1 town = 1 incident)' at the end of Events applies it: multi-town episodes split by town (largest town keeps the old ID, others get suffixes like E587-b). Rows whose place is a county, several towns or a writer's HQ (Pontefract, Lichfield, Whitehall…) stay with the main town, flagged CHECK in 'Town rule note'. Request episodes: 333 old, 404 under the rule (445 after the 11–12 Nov batch; 449 after 13 Nov; 471 after the 13 Nov L batch; 476 after the 17 Nov M batch; 483 after the N batch; 487 after the P batch; 494 after the Q batch; 498 after HO 40/4–10). No time-gap split yet (e.g. E169 Nottingham still spans 1811–12). Use this column for new rows too.
- **Routes:** requests reach HO 42 in three ways: direct to the Home Secretary; forwarded by a peer, MP or Lord Lieutenant; or made locally (to a garrison or volunteer corps) and only reported afterwards. Record which route.
- **After any edit:** run the xlsx skill's `recalc.py` and confirm 0 errors. Keep Arial and the existing look. Copy the formatting of the last row when adding rows.
- **Flag guesses.** If a role, addressee or event type is inferred rather than read, write "CHECK:" in Notes.

## Reading the HO 42 PDFs
- Caitlyn shares the PDFs through a Dropbox folder (`/joachim archival files`). Ask her for the current link. Adding `dl=1` to the link downloads the whole folder as a zip with `curl`.
- **Dropbox layout (13 Nov 2026):** one subfolder per volume, `TNA HO 42-146`, `TNA HO 50-47`, `TNA WO 32-7238` … ('/' is illegal in Dropbox names); `Parliamentary Papers` (Hansard Commons Minutes 20 Dec 1803, volunteer exemption act); `To delete/` (Duplicates = byte-identical copies, Repeat shots = second shots of the same page with nothing added, Not archive, Empty files). Kew slip photos sit in their volume's folder; the 7 Nov 12:11 group shot of 10 slips is in HO 50-50 with copies in 50-389, 50-325, 50-24. New uploads land at the top of the folder: file them into the volume folders.
- Dropbox may rename files on upload, e.g. `HO-42-33_04 (1).pdf`. List the zip's contents before extracting.
- The PDFs are scanned images with no text layer. Work in the scratchpad, not the repository:
  1. Extract the pages with `pdfimages -j`.
  2. Build thumbnail grids to find the pages with writing and skip blank backs of letters.
  3. Read every page with writing on it, one at a time.
- Each image is about one folio and carries its folio number, so use the stamped numbers to locate a range.
- Photographs of the backs of letters matter: clerks recorded the reply date and decision there.
- Never commit the PDFs. They're 50–70 MB each.
- **Caitlyn's Kew photos (from 6 Nov 2026):** they arrive in the same Dropbox folder as `Photo DD-MM-YYYY, HH MM SS.jpg`. Sort by time. A new volume starts with a photo whose **centre is a bright yellow TNA slip** (name + document reference); a small slip at the edge of a page photo is NOT a boundary. Photos before the first slip in a batch belong to the volume already open. Sort them into scratchpad folders named after the volume (e.g. `kew/HO 50-47/`). In the log: Call number = that volume, File = photo filename, PDF page no. = photo index, Image status = "Own photo taken". **Exception (7 Nov 2026):** HO 50/24 has no yellow slip; its boundary is a photo of the shelfmark on a cardboard background, taken shortly before 2pm on 7 Nov. **No retakes are possible:** log unreadable or unphotographed pages as ILLEGIBLE (in the row's Notes if a logged letter is affected, and in the Legend coverage note).

## Coverage so far (6 Nov 2026)
- **Read in full:**
  - HO 42/16 (1790), 17, 18 (Sep 1790–Jun 1791; routine, low yield)
  - HO 42/19 (Jul-Dec 1791), 20, 21, 22, 23 (1792 - early 1793), 24, 25, 26 (Jan–15 Sep 1793; HO 42/26 ends f.551)
  - HO 42/28, 29 (Jan–Apr 1794; 30 rows, mostly 1794 corps plans; 1 borderline request: Penzance volunteers vs smugglers)
  - HO 42/31, 32 (Jun–Jul 1794; 17 rows; Exeter wool-combers keep-troops request; Derby, Newcastle, Reading barracks; 42/32_01 is Bow St accounts)
  - HO 42/179 (Aug 1818; 56 rows, mostly Manchester E529 / Stockport E531 continued; Bolton; Byng refusing troops for wage disputes)
  - HO 42/152 (Jul–Aug 1816, complete): Preston riot E545, Leicester E538, Frome, Bolton, Workington/Whitehaven seamen, Bridgnorth/Wolverhampton/Dudley colliers and ironworkers, Derby depot, Newbury
  - HO 42/153, 154 (Sep–Oct 1816, complete; ~75 rows): silver-coin riots (Hull, Sunderland), North Shields seamen, Wigan, Bolton, Blackburn, Manchester, Stockport, Notts frame-breaking (Lambley), Birmingham riot 28 Oct, Walsall; Sidmouth yeomanry circular 20 Oct
  - HO 42/122 (complete), HO 42/123 (May 1812, complete), HO 42/124 (Jun 1812, complete): Apr 1812 peak (Manchester, Oldham, Rochdale, Penistone, Bridport, Salisbury, Carlisle, Birmingham, Huddersfield; Grey/Clay refusing for lack of troops); May (Lieutenancy schemes, Local Militia divisions, Watch & Ward; Wigan, Nottingham 14 May, Frome); Jun (Lancaster gaol guard). Grey: magistrates 'would have a guard in every town if they were indulged'.
  - HO 42/120 (complete), HO 42/121 (Mar 1812, complete), HO 42/122 parts 1–4 (Apr 1812): Notts assizes troop dispute (Coldham vs county JPs, Judge Bayley), Huddersfield (Radcliffe, Grey refusals), Leeds, Rawdon/Gildersome, Boston/Spilsby enclosure, Manchester Exchange riot, Middleton, Carlisle food riot, Cornwall tinners, Sheffield arms-depot riot, Barnsley, Bristol, Trowbridge, Birmingham, Coventry, Wigan, Leigh. HO 40/2 complete.
  - HO 42/119 (Jan 1812, complete) and HO 42/120 parts 01–07 (Feb 1812): Notts/Leics frame-breaking E169/E170 continued; office copies of Nov–Dec 1811 letters NOT re-logged; Leics 'Feb 1812' draft reply (HO 42/120_06) judged a misdated copy of the 9 Dec 1811 reply and dropped (CHECK).
  - HO 40/1 (complete) and HO 40/2 parts 01–23 (Feb 1812–Mar 1813; part 20 covered in Legend): Luddites. Bolton/Westhoughton E562, Stockport E563, Ashton/Hyde/Mottram, West Riding (Huddersfield, Wakefield Lieutenancy, Halifax), Manchester (Maitland), Leicester, New Mills. HO 40/2 is mostly Maj-Gen Acland's military in-letters: local requests appear as officers' reports. Duplicate copies (Secret Committee '(B)' copies) dropped.
  - HO 42/178 (Jul 1818; 34 rows: Manchester spinners E529, Stockport power-loom weavers E531, Wigan, Westbury election, Holborn fire)
  - HO 42/30 (May 1794)
  - HO 42/33 (Aug–Dec 1794)
  - HO 42/34 (Jan–May 1795; parts 04–05 read 10 Nov: 33 rows, Cornwall tinners keep-troops, Crediton, Kingswood E507, Coventry, Chudleigh, Shackerstone, soldiers rioting over prices)
  - HO 42/58 (Sep–Dec 1801; interdepartmental, 1 row: Ilfracombe barley riot, customs officers ask for horse)
  - HO 42/141 (Oct–Dec 1814; Nottingham Luddite revival Oct 1814, 200 infantry sent; Tyne seamen; Whitehaven; misfiled Nov 1811 Coldham/Sherbrooke originals now in E169)
  - **HO 42/143** (Mar 1815, London Corn Law riots, 810 pages; 89 rows HO42-1872–1960, London in E687; 6 rows in pp.0–99 have paraphrased quotes, CHECK): peers' house guards, magistrates calling troops direct from barracks, unrequested City patrols withdrawn after Lord Mayor objected; Sunderland keelmen (E690), Norwich, Ringwood, Birmingham, Oxford
  - HO 42/144 (Apr–Jun 1815, complete; parts 5–8 read 13 Nov: King's Lynn seamen request, Bardney/Tattershall dragoons request (E698), Greenwich JPs disavowing a request, Notts plot 'Soldiers all out of the Country')
  - **HO 42/180** (Sep 1818, complete; 13 Nov; 62 rows HO42-2242–2303 incl. 144 parts 5–8, 31 requests): Manchester spinners (Gray's mill attacked 2 Sep, troops in temporary barracks at the mills; E529), Stockport (Byng refuses troops unless manufacturers build barracks; E531), Ashton, Bolton (E550), Burnley (Byng/Doherty refuse dragoons; Manchester Yeomanry sent instead), Preston, Ely billeting
  - **13 Nov 'L' batch (79 PDFs; 101 rows HO42-2304–2404):** HO 42/132 (Jan–Mar 1813, one 892-p file = whole vol.; Frome Local Militia enrolment riot), 135 (Aug–Nov 1813; Banbury riot cavalry request, Chester mayor asks militia removed), 136 (catalogued Dec 1813 but parts 1–6 are 1811–13 Mendicity accounts and Manby shipwreck papers; 0 rows), 138 (whole vol.; Nottingham 1814 E169), 142 (whole vol.; Southwark election, Kingsbridge yeomanry), 145 (whole vol.; Jul–Aug 1815 Thames seamen's strike, Newark/Leicester arms guards), 175, 176 (Mar–Apr 1818; low yield, Oxfordshire yeomanry), 177 (whole vol., 929 pp; Westminster election, Trowbridge/Westbury E527), 181 (Oct 1818; Manchester King St temporary barracks), 182 (Nov–Dec 1818; Weardale/Stanhope game-law rescue, Byng 'if the case is considered of sufficient importance'), 183–186 (Jan–Apr 1819; Hunt in Manchester, St Helens colliers Feb 1819: JPs called troops bypassing Byng, Hobhouse: magistrates 'strangely mistaken their Powers'; pike scares). NOT uploaded: HO 42/133, 134, 137, 139, 140, 148 part 02, 184 part 03.
  - **17 Nov 'M' batch (31 PDFs; 37 rows HO42-2405–2441):** HO 42/125 (Jul 1812, parts 01–09), 126 (Aug 1812, 01–07), 127 (Sep 1812, parts 2–7; part 1 NOT uploaded), 128 (Oct 1812, whole vol.), 129 (Nov 1812, 01–05), 133 (Apr–May 1813, whole vol.), 134 (Jun–Jul 1813, whole vol.; pp.0–207 re-check advised), 137 (Jan–Feb 1814, whole vol.; great-snow road circulars, 0 rows). Low yield: disturbance letters had moved to HO 40. Key finds: Whitehaven potato riot Nov 1812 (Lonsdale forwards; Carlisle infantry), Bristol election riot Jul 1812 (E606), Maitland cancelling Oldham piquets ('the whole of the Army frittered in two's and three's'), Carlisle 1813 gaol, Duxbury Hall/Chorley 1813, Bideford wheat 1812. Downloaded via the shared link (no API token). Still NOT uploaded: HO 42/127 part 1, 130, 168–174, 116 part 1.
  - **'N' batch (11 PDFs; 25 rows HO42-2442–2466):** HO 42/139 (May–Jun 1814, whole vol.; Bridport Corn Bill effigies, troop of horse for empty barracks; Nottingham Union Society), 140 (Jul–Sep 1814, whole vol.; Nottingham frame-breaking revival E169, Workington riot, London peace fetes, Wapping seamen riot: Tower refused without C-in-C authority), 131 (undated 1812 misc.; HO office list 'Account of Factories Mills &c attacked and destroyed' Feb–Apr 1812; Macclesfield and Kensington patrols), 116 parts 02–05 (Jun–Aug 1811; ~0), 148 part 02 (North Shields, E788), 184 part 03 (Deal, St Helens E948). Duplicates in Dropbox top level: HO-42-139_1 (1).pdf, HO-42-184_02 (1).pdf.
  - **'P' batch (29 PDFs; 46 rows HO42-2467–2512):** HO 42/114 (Jan–Mar 1811), 115 (Apr–May 1811; Sampford Peverell), 131 parts 4–7 (1812 misc.; spring 1812 Knutsford, Leicester, Wakefield, Nottingham requests), 168 (Jul 1817; Derby/Pentrich aftermath E803, Manchester E747), 169 (Aug 1817; Derby). HO 42/130 (Dec 1812, whole vol.; 6 borderline rows HO42-2513–2518, Nottingham frame-breaking E169). **'Q' batch (27 PDFs; 32 rows HO42-2519–2550):** HO 42/170 (Sep–Oct 1817; Worcester Pitchcroft riot, Notts turn-out E169, Manchester & Salford Yeomanry founded E747 'to oppose a foreign enemy, or suppress insurrection'), 171 (Nov 1817; Derby executions, Sidmouth refuses Marlborough's yeomanry E993, South Shields naval request), 172 (Dec 1817; Chester asks 85th removed, Barming troops under a private individual, Kidderminster), 173 (Jan 1818, whole vol., 1 row), 174 (Feb 1818; King's Lynn Eau Brink navvies request approved). (The guess that Jul 1816–Feb 1818 requests were in HO 40/4–10 turned out wrong: see the HO 40/4–10 entry.) 127 part 1 and 116 part 1 read 21 Nov. Dropbox: all loose PDFs filed into TNA HO 42-NNN folders 19 Nov. Duplicate: HO-42-168_6 (1).pdf.
  - HO 42/35–40 (Jun 1795–May 1797), 41 (Jun–Dec 1797)
  - HO 42/57, 62 (May–Dec 1801)
  - HO 42/51 (Sep 1800, all parts), 52, 53 (Oct–Nov 1800), 55 (Dec 1800), 56 (Jan–Apr 1801, interdepartmental 'Domestic' volume, low yield)
  - HO 42/42–45 (1798), 46, 47, 48 (1799; security papers, low yield), 49, 50 (Jan–Aug 1800), 61 (Jan–Apr 1801)
  - HO 42/113 (Domestic, Oct–Dec 1811), 117, 118 (Aug–Dec 1811, Luddites)
  - HO 42/150, 151 (May–Jun 1816)
  - **HO 42/166, 167 (Jun 1817), 146 parts 1–5 (Sep–Oct 1815), 160 part 1** (11 Nov; 107 rows HO42-1961–2067): Pentrich rising 9–10 Jun 1817 ('there were not any Troops in Derby'; Ripley/South Wingfield/Alfreton requests), Folly Hall/Huddersfield (E776), Nottingham/Eastwood dragoons, Rochdale refused; NE seamen's strike 1815 (Newcastle mayor's cavalry request, Admiralty refused a warship as a matter 'belong[ing] to the Civil power'), Hull. Naval-force requests logged as requests with CHECK (decision pending).
  - **HO 42/158, 161, 162, 165** (Jan–May 1817; 115 rows HO42-1757–1871): Hunt's Bath/Bristol meetings (E714, E650), Birmingham and Potteries reform meetings, Manchester artillery request, Leicester artillery refused, Blanketeers 10 Mar (Byng, Oldham requisition), Manchester plot 30 Mar, Somerset colliers (Hippisley requisition), Scilly, Maryport, Alnwick, Notts assizes. Byng on Hull JPs: 'think only of preserving the Peace by Military assistance'.
  - **HO 42/155, 156, 157** (Nov–Dec 1816; 116 rows HO42-1519–1634 plus 157_2–7 in HO42-1635–1756): Spa Fields 2 Dec 1816 (E379; ~8 London requests that day, City prisons, docks, gas works, armouries), Notts/Radford guard (E573), Sheffield 3–5 Dec, Bristol (Hunt), Carlisle depot, Manchester infantry, Birmingham follow-ups. Theme: alarm about arms depots. HO 42/156_2 ff.100–117 judged from contact sheets only (re-check).
  - **HO 40/4–10 (Sep 1816–Feb 1818), read 21 Nov (84 PDFs; R batch):** almost entirely Secret Committee copies, précis books, spy reports (Oliver, Conant's London informers), seized papers and printed matter. 117 candidate rows; 77+7 dropped as copies of letters already logged from HO 42 (matched by town, date and type); 32 kept (HO42-2551 onward), mostly borderline, flagged 'Source: HO 40 Secret Committee bundle'. Conclusion: the 1816–18 requests ARE in HO 42; HO 40/4–10 duplicates them. HO 40/11 is Feb–Mar 1820 (out of period, not read).
  - **Re-reads 21 Nov:** HO 42/132 (5 of 6 rows corrected from the page), HO 42/143 pp.0–99 (5 paraphrased quotes made verbatim, writers fixed), HO 42/134 pp.0–207 (1 new row: Bristol barracks petition, Jul 1813), HO 42/156_2 ff.100–117 (1 new borderline row). HO 42/127 part 1 and 116 part 1 read (1 borderline row): HO 42 1811–19 now complete.
  - HO 40/3 (Oct 1816–Feb 1818: the 1817 Lords Secret Committee bundle; Spa Fields, Hampden clubs, Leicestershire, Lancashire; NOT 1812 Luddites)
  - **HO 50/47** (Volunteers, Jan–Jun 1800): CBS's own Kew photos, 6 Nov 2026; complete (slip photo 11:24:10)
  - HO 50/23 (Militia, Jan–May 1795): only the last photos (13:48, 27–30 May 1795, ff.233–243) uploaded; slip 11:46; photos 11:48–13:48 lost (deleted). Confirmed HO 50/23, not 50/386 (CBS opened 50/386 later). Re-order targeted: mid-Mar–May 1795, up to f.232. **Re-photographed 4 Dec 2026** (IMG_7254–7417 HEIC, slip 10:23; filed in 'TNA HO 50-23 missing start'): ff.1–225 + 233–243 now held. Skipped by choice (cards): ff.4–19, 21–26, 30–61, 65–69, 72–77, 80–82, 84, 203–204, 208–211, 226–232 (cards for 30–82 copied in 4 Dec as IMG_72xxa). Single leaves missed (likely accidental): ff.2, 109r, 123, 127, 141, 170 (copy of JP letter to Gen. Rooke), 174 cont. ff.205–207 shot before 184. Low yield: seamen-to-Navy returns, commissions. Finds: Arundel Volunteers arms request via Richmond 30 Apr 1795 (ff.199–200, A); Basset, Bath 17 Apr 1795, cavalry held by Gen. Rooke for Bristol colliers (f.169, A?, E507 CHECK) and Penryn militia objection (f.171, B); N. Riding/Essex/Worcs subscription corps (B). Not yet logged. Per-photo tables: scratchpad agents/ho5023_part1–4.md (copied to notes/HO50-23_4Dec_photo_tables.md). **f.170 re-shot 4 Dec (IMG_7418 slip, 7419–7430):** Jos. Small (JP), Bristol 16 Apr 1795, copy to Maj-Gen Rooke: Kingswood colliers 'very riotous… exacted contributions on the Kings High-way'; asks 'the absolute necessity of keeping these Troops longer in the Neighbourhood' = keep-troops request, made locally, forwarded by Basset (f.169) to Portland; E507. IMG_7421 was a misfire, deleted by CBS (not a loss).
  - **HO 50/24 (Militia, 6 Jun–30 Dec 1795; re-photographed 4 Dec 2026, IMG_7431 slip – 7567 back board; ff.1–135 'END'):** complete except cards ff.81–84, 114–119 (skipped by choice); IMG_7538 was a misfire, deleted by CBS (not a loss). Low yield: commissions. Finds: Hon. Artillery Company offers itself to the civil power, Walbrook 30 Oct 1795, Le Mesurier (ff.90–92; corps, A?); City of London Militia embodiment pressed (Eamer 3 Aug, ff.54–55; Lewes/Grose Smith Jul, ff.37–38; B); Portland copy 8 Jul re Newcastle merchants' corps offer of Feb 1795 (ff.29–30; lead: check HO 42/34). Not yet logged. Tables: notes/HO50-24_4Dec_photo_tables.md. Replaces the 7 Nov ff.85–87 photos.
  - **WO 1/626 (4 Dec, IMG_7115–7131):** 'Disposition of the Army in Great Britain in Districts and Brigades 1st November 1803', district→brigade→regiment→strength→town, c.150 English entries. Western District and other parts of the volume skipped by choice (CBS, 4 Dec). No 'skipped' card in this volume (17 photos = slip, cover, openings ff.c.503–539). Left-hand pages are blank versos; the leaves are partly tucked into the gutter, so the leftmost column (district/brigade/general headings) is clipped on some leaves (e.g. f.523), but regiment, strength and town are readable. f.538 not shot (probably totals). Usable as is. IMG_7132–7135 were misfires, deleted by CBS.
  - **WO 379/5 (4 Dec, IMG_7136–7253):** monthly returns of quarters (Jun 1797–Jan 1798, Apr and Jul 1798) + daily journal of WO march orders (Jun 1797–Jan 1798, Mar–Apr 1799, Nov 1799–Mar 1800), town level; c.1,500–1,800 orders. Cards on blank pages (gaps are in the book). Revenue/excise applications for detachments; 'remain till … & then return' moves for fairs. High value for troop locations, low for requests. IMG_7139 and 7219 were misfires, deleted by CBS (not losses).
  - **WO 17/2785 (4 Dec, IMG_7569 slip – 7656 back board; 88 photos; whole volume):** 'Monthly Return of the Quarters of His Majesty's Cavalry and Infantry / Militia Forces in Great Britain', 1 Jan 1800 – 1 Oct 1801, all 22 months; each regiment with colonel and number of troops/companies per named town (e.g. Feb 1800 '4 Nottingham B.&T., 2 Derby, 2 Leicester, 1 Loughboro''). **Passes JV's test** (JV's words: 'if one volume reads well… we check it before asking for the rest'; the units-by-town stop rule in Kew_orders.xlsx is ours). IMG_7644 (Jul 1801 militia return, 2nd opening) blurred; CBS re-shot the end of the volume 13:32–13:35 (IMG_7657 slip, 7658–7671 = May–Aug 1801 openings shot backwards, 7658 = the Jul 1801 militia opening; 7672 back board), filed in the same folder. c.4 photos/month, so the full run (2782–2796, 2812) is c.15 × 20 min, not 8–20 h (CHECK volume sizes).
  - **WO 17/2786 (4 Dec, IMG_7673 box/slip photo pointing at '2786' on the wrapper – 7757; 85 photos; whole volume):** same monthly returns, 1 Nov 1801 – 1 Aug 1803, all 22 months present (follows 2785 with no gap). No militia returns May 1802–Mar 1803 (militia disembodied in the Peace of Amiens; not a gap). From May 1803 adds 'Distribution of the Forces in [Districts / Great Britain]' with district, corps, strength and quarters. Book order is not chronological at IMG_7701–7714 (Aug–Oct 1802 sheets bound before May–Jul 1802); nothing missing. Photographed 13:37–13:46 after the 2785 re-shoot; the box also holds WO 17/2784 (not yet shot).
  - **4 Dec photos are HEIC:** converted to upright JPEG (q92) in the volume folders; HEIC originals in each folder's 'HEIC originals (unrotated)'. Log: notes/photo_rotation_log.csv. The phone re-uploaded the morning's photos 3 times: duplicates in To delete/Duplicates.
  - **Repeat-shot check (4 Dec 2026, all 4 Dec volumes):** each photo was matched against the next 3 in its volume (OpenCV ORB + homography), then confirmed by eye; of each pair the sharper photo is kept (Laplacian variance). No-benefit repeats: WO 17/2785 IMG_7604, 7614 (partial close-up), 7659–7671 (end re-shoot, duplicates the sharper 7633–7645), 7672 (back board again); WO 17/2786 IMG_7691, 7739, 7740. Keep 7657 (slip) and 7658 (replaces blurred 7644). Not repeats: 7706/7707 (7707 shows a header), WO 1/626, HO 50/23 f.170 retakes 7419–7430. All 19 moved (JPEG + HEIC original) to To delete/Repeat shots/<volume>/ on 4 Dec. Dropbox token now lives in the environment's Network secrets (proxy injects it; scratch auth.h holds a placeholder header only). **6–7 Nov batches checked 4 Dec** (1,216 photos via 1024px thumbnails; ORB match + ink-only difference, since the fixed-camera Leica shots of HO 50/47 fool a whole-image diff; all candidates confirmed by eye): 0 byte-identical; 8 no-benefit repeats moved to To delete/Repeat shots/<volume>/: HO 50-10 '07-11 09 51 20.jpg' (kept the '(1)' copy), '06-11 16 28 55'; HO 50-47 '06-11 11 30 45 (1)', '11 25 46 (1)', '11 39 13'; HO 50-48 '06-11 14 20 54'; HO 50-389 '07-11 13 36 10 (1)'; HO 50-56 '07-11 11 08 17' (kept the '(1)' copy). None is cited in the Events log. Kept as not repeats (flap open/closed or a crop showing cut-off text): HO 50-48 14:19:55/56, 14:22:14/16; HO 50-50 12:16:16/21, 12:22:15/16, 12:22:39/40; HO 50-47 11:41:33/35.
  - HO 50/386 (Secretary at War, 1795): opened by CBS on 6 Nov in the afternoon (probably the empty 15:03:49 burst); judged useless, nothing photographed. Do not re-order.
  - **HO 50/48** (CHECK: inferred; Volunteers 27 Jun–29 Dec 1800, not 1799 as catalogued): photos 6 Nov 14:17–15:03; ff.37–179 and 210–304 ('End') read, 21 rows. MISSING ff.1–36 (early Jul 1800) and ff.180–209 (c.8–23 Nov 1800; deleted). Photo 14 17 48 ILLEGIBLE (c.ff.44–47). **Re-read by CBS at Kew 4 Dec 2026: nothing new to add (gaps closed, no new rows).**
  - **7 Nov gaps reviewed with CBS (24 Nov 2026):** 10:14–10:28 (HO 51/61 checked, judged not useful), 10:38–10:48 (skimming HO 50/56), 11:19–11:38, 12:25–13:12 and 13:22–13:35 (HO 50/389) are deliberate, not losses. Only 13:38–13:50 (HO 50/24) is a real loss.
  - **6 Nov upload failure (checked 24 Nov 2026):** Dropbox has no photos, live or deleted, for 11:42–13:48, 13:48–13:58, 13:59–14:17, 14:25–14:56 (plus 15 empty files at 15:03:49): never uploaded, and CBS no longer has 6 Nov photos on the phone. Losses: HO 50/23 to f.232; HO 50/48 ff.1–36 (CBS confirms from turned pages that the photos start mid-volume) and ff.180–209; start of WO 32/7238. The yellow slip at the left edge of HO 50/48 photos 14:59:43 and 15:01:54–15:02:48 has its document line hidden under the foam wedge, so it cannot confirm the volume.
  - HO 50/30 (Militia misc.; spine photo confirms): photos 15:45–15:53, Dec 1798–Jun 1799 (Militia Reduction Bill), 2 borderline rows. 15 photos at 15:03:49 uploaded empty (lost).
  - **Batch 3 (uploaded 8 Nov; 1,322 files, 666 unique; 73 rows HO42-0797–0869):** HO 50/47 front (Leica L1170111–164, Dec 1799–Feb 1800; now complete); HO 50/10 (C-in-C 1800) ff.7–264 'END', missing ff.245–258; HO 51/61 (slip and cover only, 0 rows; CBS checked it at Kew 7 Nov 10:14–10:28 and judged it not useful: not a gap, do not re-order); HO 50/56 (1800–02); HO 50/55 (CHECK: letters 1793–99); HO 50/50 (18 Mar–16 Jun 1801); HO 50/389 (Dec 1800–May 1801, gap c.19 Apr–12 May skipped by choice per CBS 24 Nov: not a loss); HO 50/325 slip only; HO 50/24 only ff.85–87 (Oct 1795); the rest was lost in upload (CBS 24 Nov): on the Kew list, tier A.
  - **Photo clean-up rule (CBS, 9 Nov 2026):** photos of CBS's hand are boundaries around personal shots. Two hand photos with 1–5 photos between: delete all of them. A lone hand photo or any non-document photo: delete it. Done for batch 3 (12 photos removed, list in Legend; no rows affected). Batches 1–2 not yet checked (not on local disk). Apply to every new photo batch before reading.
  - **Deliberate-gap signal (CBS, 19 Nov 2026; from the next Kew trip):** a photo of a **handwritten paper saying "pages deliberately skipped"** (or similar wording) means CBS skipped pages on purpose as not relevant (the gap runs from that photo to the next stamped folio). Log the gap in the Legend coverage note as "skipped by choice", not ILLEGIBLE or missing. Gaps with no card are accidental (lost or deleted photos). Distinct from the yellow TNA slip (volume boundary) and the hand photos (personal shots). Default at Kew: photograph whole volumes (fast to shoot, and we read phone photos); skim first only when a volume may be the wrong material.
  - Leica camera files (L117xxxx.JPG) have no date (clock unset); they precede the phone photos. Sort by file number.
  - WO 32/7238 (1885 Yeomanry precedence file; formation dates of yeomanry regiments): photographed 13:58–13:59; no rows logged (reference CHECK)
  - HO 42/27 (Nov–Dec 1793; ff.1–c.884; parts 06–07 are London Gazette accounts)
  - HO 42/187–194, 195–198 (May–Nov 1819; 1819 complete, incl. Peterloo, episode E253)
  - 31 Oct 2026: the 78 PDFs above were read by parallel sub-agents under a common brief (scratchpad BRIEF.md); rows merged and spot-checked by the coordinator (2 of 2 checked rows correct; one signatory name corrected). Treat CHECK: flags in those rows with extra care.
- **Log:** 2584 events; see Summary sheet for the breakdown; 29 leads.
- **Uploaded, not yet read:** nothing (all uploads to 13 Nov read, incl. the L batch). HO 42/148 part 02 was never uploaded. 11–12 Nov batch (HO 42/146–149, 159, 160, 163, 164, 166, 167; 75 parts) gave 281 rows (HO42-1961–2241), 88 requests in 45 town-incidents; 1815 NE seamen (E788), 1815 Wolverhampton/Bilston colliers (E831), Pentrich/Folly Hall, Feb 1817 Spa Fields and Portsdown (E834, E836). Tool: scratchpad tools/towncol.py recomputes the town-rule columns after each merge.
- **Division of labour with JV (21 Nov 2026):** JV's team downloads HO 42/63–112, 16, 19–23, 30, 33 and 54 themselves; CBS does NOT add those. CBS adds only Kew photos and digital items Claude suggests. CBS already holds WO 1, WO 4 and WO 5 photos from earlier trips (in other Dropbox folders; check which volumes before counting WO 5 for JV).
- **WO 1/1089 vs 1097 (settled 24 Nov 2026 by CBS, from content not the slip):** the 26 Mar 2025 photo session (10:52–11:31; originals `20250326_*.heic`) is **WO 1/1097** (Misc. in-letters A–L, 1795): opens with Col. George Bernard, 84th Regt, to Dundas (signed 8 Jan 1794, docketed 8 Jan 1795 = 1795) and G. Best to Nepean, 20 Jan 1795. The slip in the photos is ambiguous; don't trust it. In the shared War Office folder these photos sit in BOTH 'WO 1-1089' and 'WO 1-1097' (relabelled copies); **WO 1/1089 (Series II correspondence I–L, 1795) has NOT been photographed**. JV thought the reverse. The War Office folder is shared: do not rename or move anything in it; CBS/its owner fixes the labels.
- **Kew plan:** `Kew_orders.xlsx` (Friday 21 on-demand; Saturday 12 add-ins; already ordered). See notes/03.
- **Not uploaded (as of 5 Nov):** HO 40/1–2 (1812 Luddites; digitised); HO 42/28–29, 31–32 (Jan–Jul 1794); 119–131 (1812); 178–179 (1818); 152–157 (Jul–Dec 1816); 158–172 (1817). All are free TNA downloads per Discovery.
- **Theme from 1800 volumes:** volunteers unreliable or mutinous on food prices (Bolton, Potteries, Stafford, Exmouth/E. Devon); some reinforcements were unrequested (Birmingham, Nov 1800).

## Period and series (decided 26 Oct 2026)
- **Period:** 1790–1819.
- **Series:**
  - **Up to 1811:** HO 42 only.
  - **From 1812:** HO 40 (Disturbances Correspondence) as well as HO 42. Disturbance letters were moved out of HO 42 into HO 40 from 1812 (Bend, ch. 3).
  - **Caution:** the split wasn't continuous. Bend finds disturbance letters back in HO 42 for Jul 1813–Jun 1816 and Mar 1818–Jan 1820, so check both series for 1812–1819.
  - This rule is also in the spreadsheet's Legend sheet.

**Order for reading the remaining HO 42 volumes** (dates from TNA's Discovery API, `/API/records/v1/children/C8906`):
1. **Food crises:**
   - 35, 36, 37, 38 (Jun 1795–Apr 1796)
   - 49, 50, 51, 52, 53, 55 (1800)
   - 56, 61 (Jan–Apr 1801)
2. **Next:**
   - 19 (late 1791, Priestley riots)
   - 20–23 (1792–early 1793)
   - 39–40 (May 1796–May 1797, militia riots)
   - 57, 62 (May–Dec 1801)
   - 150–151 (May–Jun 1816, East Anglian bread riots)
   - 113, 117, 118 (late 1811, Luddites)
3. **Later:**
   - 42–45 (1798)
   - 178–179 (Jul–Aug 1818)
   - 187–198 (1819, Peterloo)
   - 24–29, 31–32 (rest of 1793–94)
   - 17–18 (rest of 1790–91)
4. **Skip:**
   - 63–112 (1802–10, quiet)
   - 54 (questionnaires)
   - 59–60 (Bruce report)

## Next steps (proposed to JV; awaiting answers)
1. HO 42, 1795–1801.
2. Wells, *Wretched Faces*, pp. 419–40: a table of about 200 food riots and which force was used. That page range is *reported* by another session and not yet checked. It would give a count of riots independent of HO 42.
3. A single trip to The National Archives at Kew for HO 50 (military correspondence) and selected HO 43 volumes. Neither is digitised. Caitlyn is in Rugby, so it's a day trip; the alternative is a paid researcher or TNA's copying service.

**Questions put to JV:**
- What counts as a request: only those made to the Home Secretary, or any request for military help?
- Do requests to *keep* troops count?
- Should the period extend past 1801?
- Is there budget for a Kew trip?

## Known problems
- Legend coverage cell hit Excel's 32,767-char limit on 31 Oct 2026: notes from HO 42/42_4 to 6 Nov were truncated and lost. Continuation row 'Coverage - status (cont., 8 Nov 2026)' added; flush.py now starts new rows before the limit.
- Fixed 5 Nov 2026: addrows.py had been stretching the Lookups range in the Home Secretary formula (should be $A$2:$A$20 / $B$2:$B$20). All rows reset; values were unaffected.
- The network settings for this environment have blocked `uhra.herts.ac.uk` (Bend's thesis) at least once. Retrying later worked.
- An earlier session dated the Oxford reply 1801. It is HO 43/12 pp. 106–7, **8 Sep 1800**.
- Oxford 1800 RESOLVED (HO 42/51 ff.59, 94): Hughes was "surprized" troops came; they were sent unrequested (Bend correct). Logged as HO42-0094 (Other).
- The Contentious Gatherings dataset (Horn & Tilly, ICPSR 8872) covers the London region only for 1758–1820. It is **not** a national count of riots.
- Use they/them for people unless their pronouns are known.
