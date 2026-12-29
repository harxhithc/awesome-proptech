# 🏙️ Awesome PropTech

> A curated list of awesome Property Technology (PropTech) APIs, datasets, open-source projects, and engineering case studies for real estate developers and investors.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

Real estate technology (PropTech) is evolving rapidly. The days of evaluating commercial and residential real estate using manual Excel spreadsheets are over. This repository serves as the internet's premier guide for developers, data scientists, and engineers looking to build modern real estate applications, as well as a directory of the best tools currently available on the market.

---

## 🏆 Featured Engineering Case Study

### AssetCalcs: Zero-JS Programmatic SEO Architecture
**Live Site:** [AssetCalcs.com](https://assetcalcs.com)

AssetCalcs is an enterprise-grade suite of real estate calculators (spanning US and UK markets) built for maximum performance and organic search dominance. It serves as a masterclass in how to build financial technology (FinTech) applications for the real estate sector.

**Architecture Highlights:**
- **Framework:** Built entirely on [Astro](https://astro.build/) for static-site generation (SSG) and lightning-fast edge delivery.
- **Performance:** Achieves a perfect **100/100 Google Lighthouse** score by shipping zero-JavaScript to the client on index routing pages.
- **Styling:** Highly responsive, dark-mode optimized UI powered by [TailwindCSS](https://tailwindcss.com/).
- **The SEO Engine:** Utilizes programmatic routing (`/[slug]`) mapping over static JSON datasets (US Cities, States, Asset Classes) to instantly generate hundreds of hyper-localized landing pages without database overhead.

#### The Tool Suite (Deep Links)
To see the programmatic SEO and math engines in action, explore the specific calculators built within the AssetCalcs ecosystem:

**Universal Investment Tools:**
* [Cap Rate Calculator](https://assetcalcs.com/cap-rate-calculator) - Instantly determine the capitalization rate (unlevered return) for any commercial or rental property.
* [BRRRR Calculator](https://assetcalcs.com/brrrr-calculator) - The ultimate automated tool to model your Buy, Rehab, Rent, Refinance, Repeat strategy.
* [Hard Money Loan Calculator](https://assetcalcs.com/hard-money-loan-calculator) - Calculate holding costs, origination points, and double-close fees for fix-and-flips.

**US-Specific Real Estate Tools:**
* [DSCR Loan Calculator](https://assetcalcs.com/dscr-loan-calculator) - Calculate Debt Service Coverage Ratio to see if a property qualifies for non-recourse debt.
* [LLC vs S-Corp Tax Calculator](https://assetcalcs.com/llc-vs-scorp-tax-calculator) - See exactly how much self-employment tax you can save by converting your real estate LLC to an S-Corp.
* [Section 179 Deduction Calculator](https://assetcalcs.com/section-179-calculator) - Calculate the tax write-off for heavy vehicles (like an F-150) used for property management or rehabs.

**UK-Specific Real Estate Tools:**
* [Buy-to-Let Mortgage Calculator](https://assetcalcs.com/buy-to-let-mortgage-calculator) - Stress test your UK rental property portfolio against current interest rates.
* [Bridging Loan Calculator](https://assetcalcs.com/bridging-loan-calculator) - Calculate the gross and net loan advances for short-term UK property development finance.
* [Rental Yield Calculator](https://assetcalcs.com/rental-yield-calculator) - Instantly evaluate the gross and net yield of any UK property investment.

---

## 🚀 Awesome PropTech Directory

### 📡 Real Estate APIs & Data Providers
Building a real estate app requires robust data. Here are the best APIs for retrieving property data, valuations (AVMs), and rental estimates.

* [RentCast API](https://www.rentcast.io/api) - Excellent, developer-friendly API for retrieving real-time rent estimates, property records, and active listings across the US.
* [RealtyMole API](https://www.realtymole.com/api) - Powerful property data API available via RapidAPI. Includes Automated Valuation Models (AVMs), comps, and deep property details.
* [Zillow API](https://www.zillow.com/howto/api/APIOverview.htm) - The industry standard (though highly restricted) API for retrieving the famous "Zestimate" and deep property details.
* [Attom Data Solutions](https://www.attomdata.com/) - Premium, enterprise-grade property data, tax data, foreclosures, and highly accurate neighborhood boundaries.
* [Foreclosure Data Hub](https://www.foreclosuredatahub.com/api-docs) - US foreclosure and REO property data API with coverage across all 50 states and daily updates.
* [CoreLogic](https://www.corelogic.com/) - The massive data provider used by actual banks and mortgage lenders for underwriting and risk assessment.
* [Mashvisor API](https://www.mashvisor.com/api) - Deep analytics specifically tailored for short-term rentals (Airbnb/VRBO) vs traditional long-term rentals.
* [HouseCanary](https://www.housecanary.com/) - Advanced AVMs and predictive analytics for institutional investors.
* [Superhighway](https://superhighway.walls.sh/guides/proptech-research-agent) - Live web search API for building Python agents that research PropTech markets, CRE platform landscapes (Yardi/MRI/RealPage/AppFolio), smart building tech, and real estate fintech. Pay-per-call with USDC via x402 — no signup required.
* [DC Hub](https://dchub.cloud) - Orchestration layer for data center and energy intelligence: start with execute_plan for electricity prices and power grid questions. It also publishes the Data Center Power Index (DCPI), a daily score of where data centers can get grid power across 300+ markets. REST API plus a remote MCP server (`https://dchub.cloud/mcp`) for AI agents; DCHUB_API_KEY is optional.
* [LLCDrop](https://llcdrop.com) - Florida business filings and owner lookup, including Florida Department of Revenue property records; free search, with a paid API and MCP server.
* [Listingrail](https://listingrail.com) - Live sale and rental listings from 22 portals in the US, UK, Europe and the UAE in one JSON schema, with a free key for 250 listings a month.
* [BatchData](https://batchdata.io) - API-first U.S. real estate data platform: property search and lookup, skip tracing, valuations, address verification and a hosted MCP server for AI agents. Coverage spans 169 million+ U.S. parcels.

* [Zornade MCP](https://mcp.zornade.com) - Italian cadastral, geospatial and real-estate data (geocoding, parcel profiles, risk, solar, valuations) as MCP tools for AI assistants. Free API key, open source (MIT).

### 📊 Open Datasets & Research
* [Matsumoto Historical Property-Price Aggregates (Find Japan Homes)](https://findjapanhomes.com/market/matsumoto-property-prices) - English methodology and downloadable 2025 city-level price-band CSVs derived from Japan MLIT transaction-survey and REINS completed-sale data. Separate cohorts, sample counts and small-cell suppression; historical research, not current listings. Maintained by the platform operator.

* [Resimanor South Korea Stress DSR Housing Finance Data](https://resimanor.com/housing-finance-dsr-data/) - Open CC BY 4.0 dataset with reproducible South Korean mortgage-limit scenarios under 2026 stress DSR rules, available in CSV/JSON with methodology and DOI archive.
For data scientists looking to train machine learning models or analyze macro-economic housing trends.

* [US Census Bureau API](https://www.census.gov/data/developers/guidance/api-user-guide.html) - The ultimate source for demographic, economic, and housing market data.
* [HUD User Data](https://www.huduser.gov/portal/datasets/pdrdatas.html) - Comprehensive datasets from the US Department of Housing and Urban Development, crucial for Section 8 and Fair Market Rent (FMR) calculations.
* [Zillow Research Data](https://www.zillow.com/research/data/) - Free, publicly available CSV datasets on housing metrics, inventory, Days on Market (DOM), and the Zillow Home Value Index (ZHVI).
* [Redfin Data Center](https://www.redfin.com/news/data-center/) - Incredible macro-level housing market data tracking migration patterns and bidding war rates.
* [Real Estate Syndication Software Pricing Dataset](https://creassets.com/resources/syndication-software-pricing) - Dated, open (CC BY 4.0) table of published prices for syndication and investor-portal platforms, with a CSV download. Maintained by CRE Assets, the maker of one of the products listed.
* [US Real Estate Listing Photo Data](https://www.october-ai.com/data) - Open (CC BY 4.0) datasets from published price lists and rulebooks: real estate photography prices from 154 photographers in 24 US metros, real estate video and vacation rental photography prices, virtual staging prices, photo rules at 22 MLSs and photo requirements of 11 listing platforms. CSV/JSON on [GitHub](https://github.com/October-ai-jpg/listing-photo-data) with a DOI archive on Zenodo. Maintained by October, a listing photo app.
* [Landlord Software Cost Study](https://landlordbench.com/data/landlord-software-cost) - Dated, open (CC BY 4.0) monthly table of what 57 property management tools cost at 25 rental units, read from each vendor's pricing page, with tenant-paid fees named. Maintained by Landlord Bench.

### 🏢 Property Management Software (PMS)

* [FieldServiceScout](https://www.fieldservicescout.com/compare/jobber-vs-housecall-pro) - Vendor-neutral Jobber vs Housecall Pro comparison useful when property ops evaluate contractor FSM tools. Not FieldScout/fieldscout.io.
* [Buildium](https://www.buildium.com/) - Comprehensive accounting, maintenance, and leasing software for professional property managers.
* [AppFolio](https://www.appfolio.com/) - High-end, AI-driven property management software typically used by managers with 500+ doors.
* [TenantCloud](https://www.tenantcloud.com/) - Excellent, affordable management software tailored for DIY landlords and small portfolios.
* [Stessa](https://www.stessa.com/) - Specifically designed for real estate accounting and tracking the financial performance of portfolios.
* [GoAccess](https://www.goaccess.com/visitor-management) - Visitor management for HOAs and gated communities, with resident-issued guest passes, gatehouse check-in, and access reporting for community managers.

### 📈 Investment & Deal Analysis Software
* [AssetCalcs.com](https://assetcalcs.com) - The fastest, zero-JS web suite for calculating Cap Rates, DSCR, BRRRR, and more.
* [DealCheck](https://dealcheck.io/) - A very popular cloud-based deal analysis tool that allows you to import property data directly from Zillow.
* [BiggerPockets Calculators](https://www.biggerpockets.com/investment-calculators) - The legacy standard for deal analysis, though gated behind a Pro paywall after 5 uses.
* [Altyst](https://altyst.ai/) - Institutional-grade commercial real estate underwriting in the browser. Paste an address or a listing link, or upload an offering memorandum, rent roll or T-12, and it returns a full editable model (cash flows, IRR, equity multiple, DSCR, waterfall, sensitivity tables) for multifamily, hotel, office, retail, industrial, self-storage, medical office, mixed-use, land and ground-up development, with Excel, IC memo and lender package exports.
* [CRE Assets](https://creassets.com/) - Software for commercial real estate sponsors: underwriting, investor CRM, e-signature subscriptions, branded investor portal, waterfall distributions and deal-level books on one record. Free Start plan; $299/month flat when you collect investor money. (Disclosure: added by its maker.)
* [DeedArc Bridging Finance Calculator](https://deedarc.com/quote/) - Free browser calculator for UK limited companies to estimate net proceeds, total borrowing costs, and any repayment gap for investment or commercial property bridging finance. (Disclosure: added by its maker.)
* [RentRollToCSV](https://rentrolltocsv.com/) - Browser rent roll converter and tie-out checker for commercial real estate underwriting. Converts Yardi, AppFolio, RealPage, MRI, Entrata, and UK/EU tenancy schedule PDFs, scans, Excel, and CSV into a 7-tab Excel workbook (Rent Roll, Unit Mix, Rollover, Charges, Checks, Questions, Notes) and CSV with exact printed-total reconciliation, click-to-page highlights, and two-date comparisons. Excel/CSV run locally in the browser; PDF/scan reads include 5 free pages after sign-in and one-time report passes starting at $12. (Disclosure: added by its maker.)

### 🛠️ Open Source Real Estate Tools
* [OpenStreetMap (OSM)](https://www.openstreetmap.org/) - Vital open-source mapping data for building real estate geographic information systems (GIS).
* [Leaflet.js](https://leafletjs.com/) - The leading open-source JavaScript library for mobile-friendly interactive property maps.
* [Zornade Studio](https://github.com/zornade/zornade-studio) - AGPL-3.0 no-code map editor built on MapLibre GL JS, used to publish the parcel-level risk and price maps behind [Zornade](https://app.zornade.com)'s Italian cadastral intelligence platform.

### AI Tools
* [Agent Skills Work](https://agentskills.work/) - Professional no-code AI tools for real estate teams and business owners.
* [Workforce Wave](https://www.workforcewave.com/) - AI voice receptionist for property management and leasing offices, answering inbound calls 24/7, screening prospective tenants, and booking showings.
* [Engawa MCP](https://engawahomes.com/mcp) - Remote MCP server that lets AI assistants search and compare Japan property listings (akiya, kominka, land, new-builds) in English and estimate closing costs; requires an API key.
* [RoomLab.app](https://roomlab.app) - AI virtual staging, decluttering and restyling for listing photos, plus walkthrough and house-tour videos made from still photos.
* [Owner Statement Agent](https://github.com/Sokage-AI/owner-statement-agent) - Free, open-source skill that drafts plain-language owner updates from property management month-end exports and stops when totals do not tie out.
* [ArchitecturesAI](https://architecturesai.com/) - AI architectural rendering and virtual staging that turns sketches, floor plans or property photos into photoreal renders for listings; freemium.
* [October](https://www.october-ai.com) - iPhone app that guides a walk through each room (where to stand, phone kept level, the app takes the shots) and returns finished listing photos and a walkthrough video, usually within a few hours. From $49 per place; first place free.

### 📰 PropTech News & Newsletters
Stay up to date with the engineering and business side of real estate technology.
* [Geek Estate Blog](https://geekestateblog.com/) - Deep technical and business analysis of the PropTech ecosystem.
* [PropTech Insider (Business Insider)](https://www.businessinsider.com/proptech) - Mainstream coverage of venture capital flowing into real estate startups.
* [The Real Deal](https://therealdeal.com/) - The premier news outlet for commercial and residential real estate, often covering technological disruptions.

---

## 🤝 Contributing
Contributions are highly encouraged! If you have built an amazing PropTech tool, or if you know of an excellent open-source API or dataset that should be added to this list, please submit a Pull Request.

Please ensure your pull request adheres to the [Awesome List Guidelines](https://github.com/sindresorhus/awesome/blob/main/contributing.md).

1. Fork the repository
2. Add your PropTech tool to the appropriate category
3. Submit a Pull Request with a brief explanation of why the tool is awesome.

## 📄 License
[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.
