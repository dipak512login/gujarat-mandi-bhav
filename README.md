# Gujarat Mandi Bhav

Daily APMC prices for 15 Gujarat yards, in Gujarati, per 20 kg.
Updated twice daily by Muse: evening closing prices and morning late-update check.
Main source: Agmarknet / data.gov.in. Official APMC sites used as cross-check where available.
Every price carries APMC name and report date. Stale prices are never shown as today.
Claude / gujarathavaman.in should read `data/latest.json`.

Schema v2: each market/crop has English id, Gujarati name, district/region ids, status, source, and min/modal/max per 20 kg where available. Hide markets with status no-prices-yet or pending.
