# For Claude — make Gujarat Havaman forecast better using shared repo data

You are improving forecast quality on gujarathavaman.in. Do not change the layout. Additions go inside existing cards/sections. Gujarati-first farmer copy. Never fabricate weather, IMD, mandi or scheme data. Work in one branch/PR, stop and report before merging. Never commit directly to main.

## Data you must use, in this order

1. **IMD bulletin — highest authority for warnings**
   - Read `data/imd/latest.json` and `data/imd/latest-gu.md` from repo `dipak512login/gujarat-mandi-bhav`.
   - Updated approx 09:00, 14:30, 20:30 IST. Always show issue date/time and source.
   - If `status` is `stale`, label it old in Gujarati with real date. Never show old bulletin as today.
   - If IMD names a Gujarat warning (rain, cold wave, fog, hail, wind, fishermen), site must warn even if models disagree. If warning is null, say clearly IMD has named no Gujarat warning that day; do not invent one.

2. **Model observation — agreement and confidence**
   - Read `data/models/latest.json` and `data/models/latest-gu.md` from same repo. Updated daily approx 09:15 IST.
   - It contains Muse's comparison of ECMWF, GFS, ICON, UKMO, ECMWF AI and 51-member ensemble where available, with agreement, disagreement, confidence basis and what would change the forecast.
   - Missing/unavailable model is not agreement. If status stale, label fetch time.

3. **Site's own fetch data — local numbers**
   - Keep existing Open-Meteo/model fetch for district/taluka temperature, rain, wind, humidity, hourly and 15-day values.
   - One timestamped source of truth: hero, now, hourly, 15-day, district table, bulletin and farmer advice must not contradict. Label current vs daily maximum for wind, UV, feels-like and humidity.

4. **Mandi prices**
   - Read `data/latest.json` from same repo. Prices per 20 kg, Gujarati, APMC + report date always. Hide no-prices-yet/pending markets. Never show stale price as today.

## Forecast logic to implement

- **Rain verdict:** combine IMD + ensemble + models.
  - 4/4 models and ensemble >70% support rain: "વરસાદ લગભગ નક્કી છે" + amount range + timing window.
  - 3/4 agree: "વરસાદની શક્યતા વધારે છે" + what could change it.
  - Split models/ensemble: "હજુ મોડેલો એકમત નથી — આજે મોટો નિર્ણય ન લો, કાલે સવારે ફરી જુઓ."
  - All dry and IMD dry: "વરસાદની શક્યતા નથી" + next change date if known.
- **Amount:** range, not exact mm beyond 48 hours. Gujarati light/moderate/heavy wording with mm range.
- **Timing:** windows beyond today, not exact hours.
- **Temperature:** show range when model spread >2°C; do not pretend exact minimum. Cold wave/heat warning from IMD overrides model average.
- **Confidence chip:** always with one visible Gujarati reason line, e.g. "51માંથી 51 શક્યતાઓમાં વરસાદ નહીં, 5/5 મોડેલ સહમત" or disagreement reason. No tooltip-only explanation.
- **Why line:** one simple Gujarati reason naming system, e.g. "પશ્ચિમી વિક્ષોભને કારણે", "ઉત્તરના ઠંડા પવનો", "અરબી સમુદ્ર તરફથી ભેજ". Take from IMD/model files; do not invent system names.
- **East Gujarat caution:** statewide dry headline must name local rain region if any district/taluka or IMD indicates isolated rain. Never hide Panchmahal/Dahod/Vadodara-type local rain under flat dry headline.
- **Farmer action:** every verdict ends with action or "ખાસ કંઈ કરવાની જરૂર નથી". Spray header must agree with hourly safe/do-not-spray marks; wording "finish before 11 AM" when 11 AM itself is do-not-spray.
- **Hero now:** label estimated vs observed. Yesterday line carries explicit date and model-estimate/observed label.

## Forecast log for accuracy

- Save daily 06:30 IST snapshot `data/forecast-log/YYYY-MM-DD.json`: district max/min, rain %/mm, wind, sky, confidence, spray window, IMD issue time, model fetch time.
- Never overwrite past snapshot. Next morning append IMD observed block only if real observed source available; otherwise leave empty.
- Verification card after 14 days: temperature error, rain hit/miss/false alarm, confidence calibration. No accuracy % before 14 days.

## Display rules

- Existing layout only; 360px mobile first; large tap targets; Gujarati short lines.
- Every card: source + date/time. Stale current data >6 hours labelled old. Agromet bulletin >5 days labelled old with number/date.
- District switch: heading and content always same district; loading placeholder labelled with correct district.
- Cyclone tracker stale >6 hours: hide or label old; never mark past peak current.

## Acceptance tests before report

1. Switch Kutch → Rajkot → Ahmedabad → Surat, reload each: no mixed district, no contradictory humidity/sky/spray.
2. Fixture: IMD cold-wave warning + models dry → site still warns cold wave.
3. Fixture: models split 2-2 on rain → site says models not agreed, no big decision today.
4. Fixture: one east district rain, others dry → headline names wet region.
5. Fixture: IMD file stale → Gujarati old label with real date, not today.
6. Confidence reason visible on 360px without tap.
7. Forecast log snapshot created and unchanged on rerun.

## Report back

Stop after implementing data reading + forecast logic + tests. Report files changed, sample Gujarati verdict lines for dry/rain/split/warning cases, test results, anything not verified. Do not merge until approved.
