# Disposable phone numbers

A daily-updated list of phone numbers offered by public receive-SMS / temporary-number
services — the numbers people use to get past SMS verification without giving you a number of
their own. With the metadata to judge each entry: country, number type, carrier, and when
we first and last saw it.

Maintained by [ThreatBite](https://threatbite.com/), an identity-signal API by [Optimatiq](https://optimatiq.com/).

[![Numbers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Foptimatiq%2Fthreatbite-disposable-phone-numbers%2Fmain%2Fmeta.json&query=%24.row_count&label=numbers)](meta.json)
[![Built](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Foptimatiq%2Fthreatbite-disposable-phone-numbers%2Fmain%2Fmeta.json&query=%24.generated_at&label=built)](meta.json)

## Files

| File | What it is | Use it when |
|---|---|---|
| `numbers.txt` | one number per line: E.164 digits without `+`, sorted | you just want to block |
| `numbers.csv` | the same numbers with metadata, `;`-separated, header row, UTF-8 | you want to score or investigate |
| `meta.json` | build date, covered range, row count | your loader checks freshness before importing |

Columns in `numbers.csv`:

| Column | Meaning |
|---|---|
| `number` | the number, E.164 digits without `+` (e.g. `4917612345678`) |
| `country_calling_code` | E.164 country calling code (`49`); `0` when the number could not be parsed |
| `country_code` | ISO 3166-1 alpha-2 (`DE`) |
| `country_name` | country name |
| `number_type` | `mobile`, `voip`, `fixed_line`, `toll_free`, … or `unknown` — from libphonenumber |
| `carrier` | carrier name from libphonenumber; empty when unknown |
| `first_seen` | first time we saw it listed, ISO 8601 |
| `last_seen` | last time we saw it listed, ISO 8601 |

Empty means unknown. Fields containing `;` are quoted.

## Coverage

The list contains numbers **first seen at least 14 days before the build date** and **seen
within the last 12 months**. In other words:

- a number that we discovered in the last 14 days is **not** here yet — it appears once it has
  been listed for two weeks;
- a number nobody has listed for a year is removed;
- a number listed for years and still active stays.

Numbers discovered in the last 14 days are available through the ThreatBite API — see
[Fresher data](#fresher-data).

The list is rebuilt **every day**; roughly 150 numbers arrive and a similar number leave.
Each build is one commit; its message carries the counts and the covered range, so the latest
commit line above the file list is the current status:

```
2026-09-20: +152 -147 = 54 913 numbers (first seen until 2026-09-05, last seen since 2025-09-20)
```

The same numbers, plus a checksum of each file, are in [`meta.json`](meta.json):

```json
{
  "feed": "disposable-phone-numbers",
  "generated_at": "2026-09-20T06:12:34",
  "build_date": "2026-09-20",
  "first_seen_until": "2026-09-05",
  "last_seen_since": "2025-09-20",
  "row_count": 54913,
  "added": 152,
  "removed": 147,
  "files": {
    "numbers.txt": {"bytes": 714869, "sha256": "…"},
    "numbers.csv": {"bytes": 4120033, "sha256": "…"}
  }
}
```

Dates are inclusive calendar days; the window is measured from midnight of the build date.

## Usage

```bash
# fetch the plain list
curl -sSL https://raw.githubusercontent.com/optimatiq/threatbite-disposable-phone-numbers/main/numbers.txt -o numbers.txt

# is a number on it? (digits only, no '+', no spaces)
grep -qx '4917612345678' numbers.txt && echo disposable
```

```python
import phonenumbers

DISPOSABLE = set(open("numbers.txt").read().split())

def is_disposable(raw: str, default_region: str = "DE") -> bool:
    parsed = phonenumbers.parse(raw, default_region)
    e164 = phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.E164)
    return e164.lstrip("+") in DISPOSABLE
```

Normalise before you look up: the list holds E.164 digits, so `+49 176 1234 5678`,
`0176 12345678` and `004917612345678` must all become `4917612345678` first.

Need a fixed version? Every day's build is a commit; use its hash in the raw URL instead of
`main`.

## What this list is — and is not

- **It is** a list of numbers that public receive-SMS services were offering when we looked,
  plus what libphonenumber and the services told us about them at the time.
- **It is not** a verdict on a person. **Phone numbers are recycled**: a number that a
  temporary-number service offered last year can belong to a real customer today. Look at
  `last_seen`, prefer a short window for hard blocks (`last_seen` within 90 days is a
  reasonable start), and never use this list alone to deny service — treat a match as one
  signal in a signup or risk flow.
- A number missing from the list is not evidence of anything.

## Report a number that should not be here

Your number, or a customer's, on the list? Open an issue with the
[removal template](../../issues/new?template=remove-number.md). We check and answer within
seven business days; a confirmed removal takes effect with the next daily build and the number
is kept off the list afterwards.

## Fresher data

This list is 14 days behind by design. The same data with hours of lag — plus number
validation, carrier and type lookup, disposable-email checks and a JSON API — is the
**ThreatBite API**:

- website: https://threatbite.com/
- company: https://optimatiq.com/
- on RapidAPI: https://rapidapi.com/optimatiq-optimatiq/api/threatbite-phone-number-validation-optimatiq — free tier, 500 requests/day
- direct access or bulk feeds: [contact@optimatiq.com](mailto:contact@optimatiq.com)

## Licence

[CC BY 4.0](LICENSE). Some entries come from these public lists and stay under their licences; keep
this section with the data when you pass it on:

- [castle/disposable-phone-numbers](https://github.com/castle/disposable-phone-numbers): Copyright (c) 2026 Castle, MIT
- [iP1SMS/disposable-phone-numbers](https://github.com/iP1SMS/disposable-phone-numbers): Copyright (c) 2018 iP.1 Networks AB, MIT

<details>
<summary>MIT licence text</summary>

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
