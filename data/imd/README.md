# IMD bulletin feed

Updated by Muse 3 times daily (approx 09:00, 14:30, 20:30 IST) from IMD All India Weather Forecast Bulletin. Morning 9 AM because IMD sometimes updates late.
Site reads data/imd/latest.json only. Keep issue_date, issue_time_ist, status, source, source_url; warnings one row per date including warning:null; structured type/area/spread; systems name_gu/where_gu; temperature_gu.
Only IMD words translated; no own forecast/advice/agromet. If unreachable, do not change issue_date; status stale. JSON must parse; failed run leaves last good file.
Archive: data/imd/archive/YYYY-MM-DD-<morning|afternoon|evening>.json
