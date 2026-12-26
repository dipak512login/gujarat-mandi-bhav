# IMD bulletin feed

Updated by Muse 3 times daily (approx 09:00, 14:30, 20:30 IST) from the IMD All India Weather Forecast Bulletin. Morning fetch is at 9 AM because IMD sometimes does not update before 9 AM.
Claude / gujarathavaman.in should read `data/imd/latest.json` (machine) or `data/imd/latest-gu.md` (Gujarati readable).
Rules: verify issue date/time inside bulletin; if no new issue, keep previous file with its real date and status stale; never show old bulletin as today; always display issue date/time and source; Gujarat warning null means IMD named no Gujarat warning that day.
Archive: `data/imd/archive/YYYY-MM-DD-<morning|afternoon|evening>.json`.
