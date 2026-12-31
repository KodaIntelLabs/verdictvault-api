# VerdictVault API — U.S. Case Law & Legal Research API

Search official U.S. federal court opinions and govinfo legal collections in one clean JSON API.

**Try it free on RapidAPI:** https://rapidapi.com/lefaverdakota5/api/verdictvault (BASIC plan: 100 requests/month, $0)

**OpenAPI spec:** https://koda-empire.neural-studio-lefaver.workers.dev/api/verdictvault/openapi.json

## Collections
USCOURTS (federal court opinions) · USREPORTS (U.S. Reports / Supreme Court) · BILLS · PLAW (public laws) · STATUTE · USCODE (U.S. Code) · CFR (Code of Federal Regulations) · FR (Federal Register)

## Endpoints
- `GET /api/verdictvault/collections` — list collections
- `GET /api/verdictvault/search?q=qualified%20immunity&collection=USCOURTS&court=ca9&limit=5` — keyword search with court/date filters, cursor pagination, PDF links, `format=csv` export
- `GET /api/verdictvault/package/{packageId}` — official PDF/ZIP/MODS/summary links

## Use cases
Legal research tools, case-law search, court opinion monitoring, litigation research, compliance & regulatory tracking (CFR/Federal Register), legal AI / RAG grounding on official sources.

## Pricing (RapidAPI)
BASIC $0 (100/mo) · PRO $9 (10,000/mo) · ULTRA $29 (50,000/mo) · MEGA $79 (150,000/mo)

## Keywords
case law API, court opinions API, legal research API, govinfo API, federal courts, Supreme Court, CFR, Federal Register, U.S. Code, public laws, legal data.

Legal information only, not legal advice. Not for FCRA/eligibility use. Verify records against official sources.

By Koda Intelligent Labs LLC.
