# SFR Nashville — Institutional Single-Family Rental Ownership

Interactive map and data for institutional single-family rental (SFR) landlord ownership in Davidson County, Nashville, TN.

## 🗺 Live Map

**[View the map →](https://nataliebaldacci.github.io/SFR_Nashville/)**

3,399 Nashville landlord registrations filed by institutional SFR operators, color-coded by brand. Click any point for direct links to:

- **📄 ePermits** — the Nashville permit record
- **🗺 ParcelViewer** — Metro Nashville parcel details + site plan
- **🏛 Assessor** — Davidson County property assessor card + building card
- **🛰 Aerial / Street View** — Patriot Properties aerial + Google Street View

## Operators covered

| Operator | Permits |
|---|---|
| Progress Residential | 1,144 |
| AH4R / AMH (American Homes 4 Rent) | 618 |
| Alto Asset Company | 327 |
| BAF Assets | 314 |
| Resicap | 195 |
| Normandy II | 173 |
| Tricon / SFR JV | 164 |
| ARMM Assets | 158 |
| RH Partners | 87 |
| Lamco TN | 87 |
| Main Street Renewal / Amherst | 74 |
| Yamasa Co., Ltd | 50 |
| Invitation Homes (direct) | 8 |
| **Total institutional** | **3,399** |

## Compliance overview (Big 4 SFR REITs)

| Brand | Parcels | Active registrations | Active rate |
|---|---|---|---|
| Progress Residential | 1,312 | 1,142 | 87.0% |
| Amherst Residential | 613 | 455 | 74.2% |
| American Homes 4 Rent | 1,070 | 490 | 45.8% |
| Invitation Homes | 593 | 253 | 42.7% |
| **Total Big 4** | **3,588** | **2,340** | **65.2%** |

## Data sources

- **Nashville ePermits** landlord registration API (`/api/permit/1.0/CaseAddress`, `/CaseBase`, `/CasePeople`) — 50,526 total permits, filtered to 3,399 institutional.
- **Dewey legal-entity dataset** (275K+ US LLCs/corps) for subsidiary/variant identification.
- **Davidson County Assessor** APN → ACCOUNTNUMBER crosswalk.

## Files

- [`index.html`](./index.html) — interactive Leaflet map (institutional only, 3,399 points, ~11 MB)
- [`data/`](./data) — source data (if included)

## Research context

Part of a multi-part research paper on institutional ownership and build-to-rent trends in Davidson County single-family housing.
