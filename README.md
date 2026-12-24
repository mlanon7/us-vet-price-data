# U.S. vet prices, December 2026 (corrected, release 2)

Prices that veterinary clinics post on their own websites, summarized by state, service and clinic group. Published by [PetPlanWise](https://petplanwise.com/vet-price-report/).

**Correction, December 24, 2026.** Please use `petplanwise-vet-prices-2026-12-r2.csv`. It replaces the first file, `petplanwise-vet-prices-2026-12.csv`. The first file counted chain clinics together with all other full-service clinics, and one national chain set several of its middle prices. Some of its prices were also wrong. The new file keeps chains apart, counts each chain once per state, and gives vaccine clinics held in stores their own group. For example, the first file gave $548 for a dog spay at full-service clinics. The new file gives $463 at clinics where we found no chain or corporate owner, and $533 at chains. The first file stays here, unchanged, so that older citations still work.

- File: `petplanwise-vet-prices-2026-12-r2.csv` (403 rows: 43 states, D.C. and a U.S. row `US51`)
- Services: office exam, dog spay, dog neuter, cat spay, cat neuter, dental cleaning, rabies vaccine
- Prices collected: December 2026. Released: 2026-12-24. This release is frozen; later releases get new files.
- SHA-256: `2f0d08f9994c32ee0ba9c87779da99079628cfa45248f19a24a5e1807c1f4c75`

## Clinic groups

| `clinic_group` | Meaning |
|---|---|
| `no_chain` | Full-service clinics where we looked for an owner and found no chain or company. Some may still belong to one, because clinics do not always say so |
| `chain` | Clinics that belong to a chain or a corporate owner. Each chain counts once per state |
| `low_cost` | Nonprofit, shelter, mobile and other clinics that post low prices |
| `store_vaccine` | Vaccine clinics held inside stores. Rabies price only |

## Columns

| Column | Meaning |
|---|---|
| `state` | Two-letter postal code, or `US51` for all states and D.C. together |
| `service` | One of the seven services above |
| `clinic_group` | One of the four groups above |
| `clinics` | Number of clinics behind the figure |
| `chain_state_entries` | Chains only: number of values used, one per chain and state |
| `separate_chains` | Chains only: number of different chains |
| `median`, `p25`, `p75`, `min`, `max` | U.S. dollars. All but the median are blank where a figure rests on fewer than three chain values |
| `collected` | Month the prices were read |
| `source_url` | Method page |
| `source_note` | Notes on the figure, including whether any prices are a chain's own estimates |
| `last_reviewed` | Month the row was last checked |

## Method

Only prices stated on a clinic's own site, or a price list it links to, count. Review sites, directories, news articles and search snippets do not, and no clinic was called. A posted range counts as its midpoint; a "starting at" price counts as posted. Dog spay and neuter prices are for a 40-50 lb dog where the clinic prices by weight. The one-year rabies shot is used where both are posted. A figure appears only when at least 3 clinics posted that service in that state and group. Clinic names are withheld.

Full method: https://petplanwise.com/vet-price-report/#method

## Limits

- Clinics that post prices may not charge what other clinics charge. This is not a random sample.
- Samples are small: a state figure can rest on 3 clinics, or on a single chain.
- Some chain prices are the chain's own estimates. We read the largest chain on December 6 to 8, 2026. It raised most of its prices later in December.
- These are posted prices, not quotes.

## License and credit

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit: "Source: PetPlanWise (petplanwise.com)", linked to https://petplanwise.com/vet-price-report/

Suggested citation: PetPlanWise. "Vet Price Release, December 2026, release 2." petplanwise.com/vet-price-report/.

Corrections: https://petplanwise.com/corrections/
