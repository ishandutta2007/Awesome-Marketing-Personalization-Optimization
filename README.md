# Awesome-Marketing-Personalization-Optimization
# Awesome-Marketing-Personalization-Optimization

## Top Marketing Personalization & Optimization Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Experimentation, Customer Data Platforms & Self-Hosted Personalization Engines*  
**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Marketing Personalization & Optimization**. These tools help marketers and product teams test variations, segment audiences, and deliver tailored experiences—turning customer data into real-time decisions about what to show, to whom, and when.



**Examples** include Oracle Fusion Unity (CDP), Adobe Target, Optimizely, Dynamic Yield, Kameleoon, VWO, AB Tasty, LaunchDarkly, Bloomreach, Insider, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence**, led by **GrowthBook**—an MIT-licensed experimentation platform with Bayesian statistics, warehouse-native architecture, and self-hosting that keeps the full feature set free. **Apache Unomi** provides a CDP foundation with multi-tenancy, real-time segmentation, and consent management. **PostHog** bundles analytics, feature flags, and experiments in one developer-focused stack. **Tracardi** offers an API-first, composable CDP engine for real-time personalization and orchestration. The gap versus SaaS is **visual editors and non-technical workflows**—AB Tasty and VWO let marketers build experiments without code, while open-source tools require SDK integration and engineering involvement.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms



| Company | Product | Company Size (Valuation/Revenue) | Description |
|---------|---------|----------------------------------|-------------|
| **Oracle** | [Oracle Fusion Unity (CDP)](https://www.oracle.com/) | **~$400B market cap** (public, NYSE: ORCL) | **Enterprise CDP grounded in Oracle Fusion ERP data**. **Published list pricing**: **$40 per 1,000 profiles/year** with a **5,000-unit minimum**—floor of **5 million profiles at ~$200K/year**. Behavioral sessions bill separately at **$7.50 per 1,000 pooled sessions**; Fusion Marketing Orchestration is **$50 per 10,000 contacts/year** with a 1,200-unit minimum (~$60K/year). **Standard term**: three years. **Critical caveat**: Oracle's own Forrester study shows **internal effort at ~57% of three-year cost**—the license is the minority of the bill. **Best for**: Oracle Fusion customers wanting CDP grounded in ERP data—accepting enterprise-only economics and significant implementation effort. |
| **Mastercard** | [Dynamic Yield](https://www.dynamicyield.com/) | **~$400B market cap** (public, NYSE: MA) | **AI experience platform**—personalization and experimentation for web and mobile. Named a **Gartner Leader** in 2024–2025. **Pricing**: enterprise negotiated; part of the **$50K–$300K+/year** AI experience platform category. **Best for**: enterprise retail and brands needing experimentation and personalization in one platform with strong analytics. |
| **Adobe** | [Adobe Target](https://business.adobe.com/products/target/adobe-target.html) | **~$200B market cap** (public, NASDAQ: ADBE) | **Enterprise personalization and experimentation**—A/B testing, multivariate tests, auto-targeting, and recommendations. **Pricing**: monthly activity impressions; reference pricing **$120K–$180K/year** for up to 50M impressions, **$180K–$360K/year** for 50M–200M, **$300K–$720K/year** for 200M–1B. Benchmark negotiated rates are **40% lower** at each tier. **Best for**: enterprises already on Adobe Experience Cloud wanting tight Analytics and CDP integration. |
| **LaunchDarkly** | [LaunchDarkly](https://launchdarkly.com/) | **~$3B valuation** (private, Series F 2022) | **Feature flag platform with experimentation**. **Starter $8.33/seat/month** (annual); **Pro $16.67/seat/month** (annual) adds experimentation and data export; **Enterprise** adds workflows, approvals, SAML/SCIM, and custom roles. **Best for**: enterprises already paying for LaunchDarkly flags—experimentation is an additional cost. |
| **Bloomreach** | [Bloomreach](https://www.bloomreach.com/) | **~$2.4B valuation** (private, Series E 2022) | **Commerce experience platform** with AI-driven product recommendations and personalized search. **Pricing**: quote-based on **monthly unique visitors (MUVs)** and **billable profiles**—not per-seat or feature-gated. **No free tier**; entry-level starts with a single channel like email. **Best for**: e-commerce brands wanting personalized search and recommendations. |
| **Insider** | [Insider](https://useinsider.com/) | **~$1.2B valuation** (private, Series D 2022) | **AI-native growth management platform**—web personalization, predictive segmentation, and 12+ channels. **Pricing**: **$50K–$100K+/year**, all-inclusive with web personalization and AI recommendations in base price. **Best for**: web-heavy businesses wanting more capabilities at lower total cost than Salesforce Marketing Cloud. |
| **Optimizely** | [Optimizely](https://www.optimizely.com/) | **~$400M–$500M valuation** (private, rebranded from Episerver 2021) | **Enterprise experimentation with visual editor and full-stack capabilities**. **Pricing**: custom contracts—**rarely under $30K/year**; **$30K–$100K/year** for 10M–100M events, **$100K–$400K/year** for 100M–1B, **$400K+/year** above 1B. Consistently higher absolute price than Statsig for the same volume—the premium pays for marketing-led ergonomics, visual editor, and personalization. **Best for**: marketing-led teams wanting no-code experimentation with big-company budgets. |
| **AB Tasty** | [AB Tasty](https://www.abtasty.com/) | **~$200M valuation** (private, Series C 2021) | **Experimentation and personalization with transparent self-serve pricing**. **Starter $34/month** (annual $39) covers **5,000 tested visitors/month**; **Plus $120/month** (annual $140) covers **40,000**; **Pro $370/month** (annual $390) covers **200,000**. Unused credits carry over for one year; tests suspend when credits are exhausted. **Best for**: teams wanting transparent pricing with visual editing and content personalization. |
| **VWO (Wingify)** | [VWO](https://vwo.com/) | **~$50M+ ARR** (private, bootstrapped) | **Visual editor + experiments** for marketing-led teams who don't want to code. **Pricing**: MTU-based; Growth, Pro, and Enterprise require custom quotes. Buyers with **50K–500K MTUs** and multiple modules commonly see **mid-five to low-six figures** annually. **Best for**: teams wanting an all-in-one experimentation suite with visual editing. |
| **Kameleoon** | [Kameleoon](https://www.kameleoon.com/) | **~$100M–$200M valuation** (private) | **Experimentation and personalization with prompt-based (PBX) editor**. **PBX pricing**: **30 credits/month** covers **15–30 experiments**; **100 credits** covers **50–100**; **200 credits** covers **100–200**. **Free trial**: 30 days, 10 credits, up to 5,000 MTU. **Enterprise**: 360–3,600 credits/year or custom, delivered upfront. **Best for**: teams wanting AI-driven targeting with credit-based prompt experimentation. |



## Open-Source GitHub Projects



- **[GrowthBook](https://github.com/growthbook/growthbook)**  

  **Open-source, warehouse-native experimentation platform** (MIT)—the top recommendation for teams wanting OSS with statistical rigor. **Bayesian-first**: defaults to Bayesian statistics—"92% probability variant beats control" is more intuitive than p-values. **Advanced statistics**: CUPED variance reduction, sequential testing, and multi-armed bandits on Pro plans. **Warehouse-native architecture**: connects directly to BigQuery, Redshift, Snowflake, Postgres, or ClickHouse—analyzes events at the source. **GitOps-friendly**: experiments definable as YAML in your repo with CI flows for review. **Self-hostable**: full feature set free if you run it yourself; SaaS Starter free for up to 3 users with unlimited experiments; Pro $40/user/month. **Visual editor** for no-code experiments on Pro plan. **Best for**: engineering-led teams wanting OSS + Bayesian stats with warehouse-native flexibility.



- **[Apache Unomi](https://github.com/apache/unomi)**  

  **Open-source Customer Data Platform** (Apache 2.0, v4.0.0)—**true multi-tenancy** with tenant-aware persistence, public/private API keys, and isolation of profiles, events, segments, rules, and schemas. **Unified profiles**: consolidates customer data from web, mobile, email, in-store, CRM, support desks, and IoT into persistent profiles. **Real-time segmentation and scoring** for immediate decisioning. **Privacy built in**: GDPR consent management, data portability, and privacy controls as first-class features. **AI-agent ready**: customer memory for the agentic stack—agents query and update profiles, store observations, summarize, and build segments. **Extensible**: plugin architecture with REST API, Groovy actions, and connectors. **Reference implementation of the OASIS CDP standard**. **Best for**: organizations wanting a self-hosted, multi-tenant CDP with privacy controls and AI-agent integration.



- **[PostHog](https://github.com/PostHog/posthog)**  

  **All-in-one developer platform** integrating A/B testing with analytics, feature flags, session replay, and more. **Free tier**: 1M events/month, 1M feature flag requests, 5,000 web and 2,500 mobile session recordings. **Experiments** are billed under feature flag requests—free up to 1M requests, then $0.0001/request with volume discounts. **Bayesian posteriors** computed against your chosen primary metric. **Why pick PostHog over GrowthBook**: zero setup—no warehouse to wire up; events live in PostHog. **Best for**: product teams and engineers wanting an all-in-one stack without assembling separate analytics and experimentation tools.



- **[Tracardi](https://github.com/tracardi/tracardi)**  

  **API-first, composable open-source CDP engine**—collect, model, and unify customer data for real-time personalization and orchestration. **Capabilities**: data collection from multiple sources in real time; data modeling rules to map page data to user profiles; **profile unification** with automated duplicate removal; **personalization** via real-time frontend apps injected into webpages; marketing segmentation; and orchestration as a centralized hub. **Deployment**: Docker Compose—`git clone tracardi/tracardi-api.git:1.1.x`, `docker-compose up`, access GUI at `127.0.0.1:8787`. **Best for**: teams wanting a modular, API-first CDP foundation they can tailor to their business requirements.



- **[VKRA Protocol](https://pypi.org/project/vkra-protocol/)**  

  **Open-source marketing framework for contextual product matching in LLM applications**—enables monetization while maintaining user trust and conversation quality. **"Polite Ad Network" approach**: pluggable modules for presentation (product cards without modifying LLM responses), commission extraction, conversion prediction, and ranking that balances revenue with user satisfaction. **Privacy-first**: GDPR-compliant with pseudonymization and differential privacy. **Database-agnostic**: works with any vector database implementation. **SR_query metric**: measures interruption—products with SR_query below threshold (default 0.7) are filtered out to maintain conversation quality. **Best for**: developers building monetization into LLM applications who want contextual product matching without degrading the user experience.



- **[cicerone-recommender](https://pypi.org/project/cicerone-recommender/)**  

  **Open-source recommendation system**—modular strategies including collaborative filtering (LightFM), item-based (ImplicitItemKNN), sequential (SASRec, BERT4Rec, HSTU), content-based, popular, and trending. **Sticky A/B testing**: runs experiments on whole ranking recipes (models + combiner + blending knobs), not per-source. **Eligibility rules**: cohort-based allowlists—if eligibility excludes every catalog item for a cohort, that cohort gets an empty allowlist (no silent fallback to the full catalog). **Evaluation**: offline metrics via rectools.metrics (MAP@k, NDCG@k, Recall@k). **Best for**: teams wanting a configurable recommendation engine with built-in experimentation and eligibility controls.



- **[ab (Go package)](https://pkg.go.dev/github.com/alextanhongpin/core/ab)**  

  **Enhanced A/B testing and recommendation framework** (MIT). **A/B testing engine**: consistent user assignment via hash-based bucketing. **Multi-armed bandits**: epsilon-greedy, UCB, Thompson Sampling, Bayesian bandits with real-time optimization and regret analysis. **Recommendation engine**: content-based, collaborative filtering, popularity, trending, and hybrid recommendations with configurable weights. **Advanced analytics**: conversion, revenue, engagement, retention metrics; T-tests, confidence intervals, effect size; segmentation analysis. **Feature flags**: dynamic feature toggling with targeting rules and gradual rollouts. **Best for**: Go developers wanting A/B testing, bandits, and recommendations in one package.



### Additional Strong Open-Source Options





- **FeatBit** — Open-source feature flagging and experimentation platform—self-hosted or cloud, unlimited team members, projects, and environments in the free open-source version. **Best for**: teams wanting feature-flag-heavy experimentation with data ownership.

- **Unleash** — Open-source feature flag platform—privacy-first architecture (no user PII leaves your infrastructure), remote configuration, and SDKs. **Best for**: teams wanting lightweight feature flags with on-premises hosting; does not provide full A/B test management end-to-end.

- **Mojito** — Lightweight split testing—engineering-led teams comfortable managing custom infrastructure. **Best for**: teams wanting basic split testing without a full experimentation platform.

- **Perseus** — Open-source Python framework for heterogeneous event sequences—unifies clicks, views, searches, purchases, and offers with interchangeable sequence backbones and task heads (retrieval, ranking, classification, regression). **Best for**: teams with complex, multi-schema event data wanting a unified personalization framework.



**Frameworks for building custom systems**: For **warehouse-native experimentation with Bayesian stats**, **GrowthBook** is the top OSS recommendation—self-hostable with CUPED, sequential testing, and bandits. For **a multi-tenant CDP with privacy controls and AI-agent support**, **Apache Unomi** provides tenant isolation, real-time segmentation, and consent management. For **an all-in-one analytics + experiments stack**, **PostHog** bundles feature flags, session replay, and Bayesian experiments with a generous free tier. For **a composable CDP engine**, **Tracardi** offers API-first data collection, profile unification, and real-time personalization. For **LLM application monetization**, **VKRA Protocol** provides contextual product matching with user-trust safeguards. For **configurable recommendations with built-in experimentation**, **cicerone-recommender** supports multiple strategies and sticky A/B tests. **No open-source project matches AB Tasty's transparent self-serve pricing with visual editing** or **Adobe Target's deep Analytics and CDP integration**—open-source tools require SDK integration and engineering involvement.



## How to Contribute





1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer





- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Open-source experimentation requires engineering involvement**: Tools like GrowthBook, PostHog, and Unleash rely on SDKs and code integration rather than visual drag-and-drop editors. Marketing-led teams wanting no-code experimentation should evaluate AB Tasty, VWO, or Optimizely instead.

- **Adobe Target pricing is benchmark-negotiable**: Reference pricing is **$120K–$180K/year** for up to 50M impressions, but benchmark negotiated rates are **40% lower** at each tier. Requesting an Optimizely comparison during renewal typically achieves **22–32% Target renewal discounts** vs. the initial proposal.

- **Oracle Fusion Unity has a high floor and hidden effort costs**: Published list pricing starts at **~$200K/year** for 5 million profiles before sessions, activation, or services. Oracle's own Forrester study puts **internal effort at ~57% of three-year cost**—the license is the minority of the bill.

- **Bloomreach has no free tier and no per-seat pricing**: Pricing is tied to **monthly unique visitors (MUVs)** and **billable profiles**—not seats or features. Two brands of the same size pay the same regardless of team size.

- **Insider is all-inclusive at $50K–$100K+/year**: Web personalization and AI recommendations are included in the base price, unlike Salesforce Marketing Cloud where Interaction Studio is an expensive add-on—total SFMC cost often reaches **$100K–$400K+/year**.

- **AB Tasty's credits carry over**: Unused visitor credits are valid for **one year**—you can pause testing for a month and resume later. Tests suspend when credits are exhausted, but data is preserved.



---





**Made for marketing technologists, growth engineers, and product teams evaluating personalization and experimentation infrastructure.**  

Let's make personalization choices more open, statistics-aware, and honestly scoped.