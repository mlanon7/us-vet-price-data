# U.S. vet prices, December 2026

Prices that veterinary clinics post on their own websites, summarized by state, service and clinic group. Published by [PetPlanWise](https://petplanwise.com/vet-price-report/).

- File: `petplanwise-vet-prices-2026-12.csv` (420 rows, 46 states and D.C. plus a U.S. row `US51`)
- Services: office exam, dog spay, dog neuter, cat spay, cat neuter, dental cleaning, rabies vaccine
- Clinic groups: `full_service` (private practices and chains) and `low_cost` (nonprofit, shelter and mobile clinics)
- Prices collected: December 2026. Released: 2026-12-13. This release is frozen; later releases get new files.
- SHA-256: `a17438b36890d3e6f3333c292a59bc15b3b3de47305504d026a822a991f5f71f`

## Columns

| Column | Meaning |
|---|---|
| `state` | Two-letter postal code, or `US51` for all 50 states and D.C. together |
| `service` | One of the seven services above |
| `clinic_group` | `full_service` or `low_cost` |
| `clinics` | Number of clinics behind the figure (one value per clinic) |
| `median`, `p25`, `p75`, `min`, `max` | U.S. dollars |
| `collected` | Month the prices were read |
| `source_url` | Method page |
| `source_note` | Notes on the figure, including whether any prices are a chain's own estimates |
| `last_reviewed` | Month the row was last checked |

## Method

Only prices stated on a clinic's own site, or a price list it links to, count. Review sites, directories, news articles and search snippets do not, and no clinic was called. A posted range counts as its midpoint; a "starting at" price counts as posted. Dog spay and neuter prices are for a 40-50 lb dog where the clinic prices by weight. A figure appears only when at least 3 clinics posted that service in that state and group. Clinic names are withheld.

Full method: https://petplanwise.com/vet-price-report/#method

## Limits

- Clinics that post prices may not charge what other clinics charge.
- Samples are small: a state figure can rest on 3 clinics.
- Some chain prices are the chain's own estimates, dated May to November 2025. The `source_note` column says where.
- These are posted prices, not quotes.

## License and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: "Source: PetPlanWise (petplanwise.com)", linked to https://petplanwise.com/data/#release-2026-12

Suggested citation: PetPlanWise. "Vet Price Release, December 2026." petplanwise.com/data/#release-2026-12.

Corrections: https://petplanwise.com/corrections/
