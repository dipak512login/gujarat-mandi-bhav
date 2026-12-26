# IMD bulletin feed

Updated by Muse 3 times daily (approx 08:30, 14:30, 20:30 IST) from the IMD All India Weather Forecast Bulletin.
Claude / gujarathavaman.in should read `data/imd/latest.json` (machine) or `data/imd/latest-gu.md` (Gujarati readable).
Rules: verify issue date/time inside bulletin; if no new issue, keep previous file with its real date and status stale; never show old bulletin as today; always display issue date/time and source; Gujarat warning null means IMD named no Gujarat warning that day.
Archive: `data/imd/archive/YYYY-MM-DD-<morning|afternoon|evening>.json`.
