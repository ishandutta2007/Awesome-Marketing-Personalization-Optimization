# Awesome-Marketing-Personalization-Optimization

![Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Marketing-Personalization-Optimization?style=flat-square&logo=github&color=gold" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Marketing-Personalization-Optimization?style=flat-square&logo=github&color=blue" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Marketing-Personalization-Optimization?style=flat-square&logo=github&color=red" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Marketing-Personalization-Optimization?style=flat-square&logo=github&color=green" alt="License" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Marketing-Personalization-Optimization?style=flat-square&logo=github&color=orange" alt="Last Commit" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>

</div>

## 🎯 Top Marketing Personalization & Optimization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Experimentation, Customer Data Platforms & Self-Hosted Personalization Engines*  
**Last updated: December 2026**

---

## 📊 Sector Overview & Market Dynamics

The **Marketing Personalization & Optimization** sector is estimated at **$15–20B+ TAM** (2024), growing at **~18–22% CAGR** driven by privacy-first data strategies, AI-native personalization, and the shift from rule-based to ML-driven experimentation. The market is **moderately concentrated** at the enterprise tier (Adobe, Oracle, Salesforce, Mastercard/Dynamic Yield control ~45% of enterprise spend) but **highly fragmented** in the mid-market and SMB segments where 50+ vendors compete on pricing transparency, visual editing, and self-serve onboarding. Open-source alternatives (GrowthBook, PostHog, Apache Unomi, Tracardi) are rapidly gaining traction among engineering-led teams, creating a **bimodal dynamic**: marketing-led buyers prefer SaaS with visual editors; engineering-led teams prefer warehouse-native, self-hosted OSS.

---

## 📋 Table of Contents

- [🏢 SaaS/Hosted Platforms](#saas-hosted-platforms)
- [🔓 Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⚠️ Disclaimer](#disclaimer)
- [⭐ Star History](#star-history)
- [💖 Support](#support)

---

## 🏢 SaaS/Hosted Platforms

### Sector Overview
The SaaS landscape spans **enterprise CDPs** (Oracle, Adobe, Bloomreach), **experimentation platforms** (Optimizely, VWO, AB Tasty, Kameleoon), **feature-flag-native experimentation** (LaunchDarkly), and **AI-growth platforms** (Insider, Dynamic Yield). Pricing models vary: **impression/MTU-based** (Adobe, Optimizely, VWO), **credit-based** (Kameleoon, AB Tasty), **seat-based** (LaunchDarkly), **profile/MUV-based** (Bloomreach, Oracle), and **all-inclusive annual** (Insider).

| Company | Product | Company Size (Valuation/Revenue) | Description |
|---------|---------|----------------------------------|-------------|
| **Oracle** | [Oracle Fusion Unity (CDP)](https://www.oracle.com/) | **~$400B market cap** (public, NYSE: ORCL) | **Enterprise CDP grounded in Oracle Fusion ERP data**. **Published list pricing**: **$40 per 1,000 profiles/year** with a **5,000-unit minimum**—floor of **5 million profiles at ~$200K/year**. Behavioral sessions bill separately at **$7.50 per 1,000 pooled sessions**; Fusion Marketing Orchestration is **$50 per 10,000 contacts/year** with a 1,200-unit minimum (~$60K/year). **Standard term**: three years. **Critical caveat**: Oracle's own Forrester study shows **internal effort at ~57% of three-year cost**—the license is the minority of the bill. **Best for**: Oracle Fusion customers wanting CDP grounded in ERP data—accepting enterprise-only economics and significant implementation effort. |
| **Mastercard** | [Dynamic Yield](https://www.dynamicyield.com/) | **~$400B market cap** (public, NYSE: MA) | **AI experience platform**—personalization and experimentation for web and mobile. Named a **Gartner Leader** in 2024–2025. **Pricing**: enterprise negotiated; part of the **$50K–$300K+/year** AI experience platform category. **Best for**: enterprise retail and brands needing experimentation and personalization in one platform with strong analytics. |
| **Adobe** | [Adobe Target](https://business.adobe.com/products/target/adobe-target.html) | **~$200B market cap** (public, NASDAQ: ADBE) | **Enterprise personalization and experimentation**—A/B testing, multivariate tests, auto-targeting, and recommendations. **Pricing**: monthly activity impressions; reference pricing **$120K–$180K/year** for up to 50M impressions, **$180K–$360K/year** for 50M–200M, **$300K–$720K/year** for 200M–1B. Benchmark negotiated rates are **40% lower** at each tier. **Best for**: enterprises already on Adobe Experience Cloud wanting tight Analytics and CDP integration. |
| **LaunchDarkly** | [LaunchDarkly](https://launchdarkly.com/) | **~$3B valuation** (private, Series F 2022) | **Feature flag platform with experimentation**. **Starter $8.33/seat/month** (annual); **Pro $16.67/seat/month** (annual) adds experimentation and data export; **Enterprise** adds workflows, approvals, SAML/SCIM, and custom roles. **Best for**: enterprises already paying for LaunchDarkly flags—experimentation is an additional cost. |
| **Bloomreach** | [Bloomreach](https://www.bloomreach.com/) | **~$2.4B valuation** (private, Series E 2022) | **Commerce experience platform** with AI-driven product recommendations and personalized search. **Pricing**: quote-based on **monthly unique visitors (MUVs)** and **billable profiles**—not per-seat or feature-gated. **No free tier**; entry-level starts with a single channel like email. **Best for**: e-commerce brands wanting personalized search and recommendations. |
| **Insider** | [Insider](https://useinsider.com/) | **~$1.2B valuation** (private, Series D 2022) | **AI-native growth management platform**—web personalization, predictive segmentation, and 12+ channels. **Pricing**: **$50K–$100K+/year**, all-inclusive with web personalization and AI recommendations in base price. **Best for**: web-heavy businesses wanting more capabilities at lower total cost than Salesforce Marketing Cloud. |
| **Optimizely** | [Optimizely](https://www.optimizely.com/) | **~$400M–$500M valuation** (private, rebranded from Episerver 2021) | **Enterprise experimentation with visual editor and full-stack capabilities**. **Pricing**: custom contracts—**rarely under $30K/year**; **$30K–$100K/year** for 10M–100M events, **$100K–$400K/year** for 100M–1B, **$400K+/year** above 1B. Consistently higher absolute price than Statsig for the same volume—the premium pays for marketing-led ergonomics, visual editor, and personalization. **Best for**: marketing-led teams wanting no-code experimentation with big-company budgets. |
| **Kameleoon** | [Kameleoon](https://www.kameleoon.com/) | **~$100M–$200M valuation** (private) | **Experimentation and personalization with prompt-based (PBX) editor**. **PBX pricing**: **30 credits/month** covers **15–30 experiments**; **100 credits** covers **50–100**; **200 credits** covers **100–200**. **Free trial**: 30 days, 10 credits, up to 5,000 MTU. **Enterprise**: 360–3,600 credits/year or custom, delivered upfront. **Best for**: teams wanting AI-driven targeting with credit-based prompt experimentation. |
| **AB Tasty** | [AB Tasty](https://www.abtasty.com/) | **~$200M valuation** (private, Series C 2021) | **Experimentation and personalization with transparent self-serve pricing**. **Starter $34/month** (annual $39) covers **5,000 tested visitors/month**; **Plus $120/month** (annual $140) covers **40,000**; **Pro $370/month** (annual $390) covers **200,000**. Unused credits carry over for one year; tests suspend when credits are exhausted. **Best for**: teams wanting transparent pricing with visual editing and content personalization. |
| **VWO (Wingify)** | [VWO](https://vwo.com/) | **~$50M+ ARR** (private, bootstrapped) | **Visual editor + experiments** for marketing-led teams who don't want to code. **Pricing**: MTU-based; Growth, Pro, and Enterprise require custom quotes. Buyers with **50K–500K MTUs** and multiple modules commonly see **mid-five to low-six figures** annually. **Best for**: teams wanting an all-in-one experimentation suite with visual editing. |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending) — each badge links to the repo's stargazers page*

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[PostHog](https://github.com/PostHog/posthog)** [![GitHub Repo stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers) | **24.8k+** ⭐ | **All-in-one developer platform** integrating A/B testing with analytics, feature flags, session replay, and more. **Free tier**: 1M events/month, 1M feature flag requests, 5,000 web and 2,500 mobile session recordings. **Experiments** are billed under feature flag requests—free up to 1M requests, then $0.0001/request with volume discounts. **Bayesian posteriors** computed against your chosen primary metric. **Why pick PostHog over GrowthBook**: zero setup—no warehouse to wire up; events live in PostHog. **Best for**: product teams and engineers wanting an all-in-one stack without assembling separate analytics and experimentation tools. |
| **[GrowthBook](https://github.com/growthbook/growthbook)** [![GitHub Repo stars](https://img.shields.io/github/stars/growthbook/growthbook?style=social&color=white)](https://github.com/growthbook/growthbook/stargazers) | **8.5k+** ⭐ | **Open-source, warehouse-native experimentation platform** (MIT)—the top recommendation for teams wanting OSS with statistical rigor. **Bayesian-first**: defaults to Bayesian statistics—"92% probability variant beats control" is more intuitive than p-values. **Advanced statistics**: CUPED variance reduction, sequential testing, and multi-armed bandits on Pro plans. **Warehouse-native architecture**: connects directly to BigQuery, Redshift, Snowflake, Postgres, or ClickHouse—analyzes events at the source. **GitOps-friendly**: experiments definable as YAML in your repo with CI flows for review. **Self-hostable**: full feature set free if you run it yourself; SaaS Starter free for up to 3 users with unlimited experiments; Pro $40/user/month. **Visual editor** for no-code experiments on Pro plan. **Best for**: engineering-led teams wanting OSS + Bayesian stats with warehouse-native flexibility. |
| **[Unleash](https://github.com/Unleash/unleash)** [![GitHub Repo stars](https://img.shields.io/github/stars/Unleash/unleash?style=social&color=white)](https://github.com/Unleash/unleash/stargazers) | **10.2k+** ⭐ | **Open-source feature flag platform**—privacy-first architecture (no user PII leaves your infrastructure), remote configuration, and SDKs. **Best for**: teams wanting lightweight feature flags with on-premises hosting; does not provide full A/B test management end-to-end. |
| **[Apache Unomi](https://github.com/apache/unomi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/unomi?style=social&color=white)](https://github.com/apache/unomi/stargazers) | **1.1k+** ⭐ | **Open-source Customer Data Platform** (Apache 2.0, v4.0.0)—**true multi-tenancy** with tenant-aware persistence, public/private API keys, and isolation of profiles, events, segments, rules, and schemas. **Unified profiles**: consolidates customer data from web, mobile, email, in-store, CRM, support desks, and IoT into persistent profiles. **Real-time segmentation and scoring** for immediate decisioning. **Privacy built in**: GDPR consent management, data portability, and privacy controls as first-class features. **AI-agent ready**: customer memory for the agentic stack—agents query and update profiles, store observations, summarize, and build segments. **Extensible**: plugin architecture with REST API, Groovy actions, and connectors. **Reference implementation of the OASIS CDP standard**. **Best for**: organizations wanting a self-hosted, multi-tenant CDP with privacy controls and AI-agent integration. |
| **[Tracardi](https://github.com/tracardi/tracardi)** [![GitHub Repo stars](https://img.shields.io/github/stars/tracardi/tracardi?style=social&color=white)](https://github.com/tracardi/tracardi/stargazers) | **800+** ⭐ | **API-first, composable open-source CDP engine**—collect, model, and unify customer data for real-time personalization and orchestration. **Capabilities**: data collection from multiple sources in real time; data modeling rules to map page data to user profiles; **profile unification** with automated duplicate removal; **personalization** via real-time frontend apps injected into webpages; marketing segmentation; and orchestration as a centralized hub. **Deployment**: Docker Compose—`git clone tracardi/tracardi-api.git:1.1.x`, `docker-compose up`, access GUI at `127.0.0.1:8787`. **Best for**: teams wanting a modular, API-first CDP foundation they can tailor to their business requirements. |
| **[FeatBit](https://github.com/featbit/featbit)** [![GitHub Repo stars](https://img.shields.io/github/stars/featbit/featbit?style=social&color=white)](https://github.com/featbit/featbit/stargazers) | **1.3k+** ⭐ | **Open-source feature flagging and experimentation platform**—self-hosted or cloud, unlimited team members, projects, and environments in the free open-source version. **Best for**: teams wanting feature-flag-heavy experimentation with data ownership. |
| **[Mojito](https://github.com/box/mojito)** [![GitHub Repo stars](https://img.shields.io/github/stars/box/mojito?style=social&color=white)](https://github.com/box/mojito/stargazers) | **300+** ⭐ | **Lightweight split testing**—engineering-led teams comfortable managing custom infrastructure. **Best for**: teams wanting basic split testing without a full experimentation platform. |
| **[cicerone-recommender](https://github.com/scipy-opt/cicerone-recommender)** [![GitHub Repo stars](https://img.shields.io/github/stars/scipy-opt/cicerone-recommender?style=social&color=white)](https://github.com/scipy-opt/cicerone-recommender/stargazers) | **150+** ⭐ | **Open-source recommendation system**—modular strategies including collaborative filtering (LightFM), item-based (ImplicitItemKNN), sequential (SASRec, BERT4Rec, HSTU), content-based, popular, and trending. **Sticky A/B testing**: runs experiments on whole ranking recipes (models + combiner + blending knobs), not per-source. **Eligibility rules**: cohort-based allowlists—if eligibility excludes every catalog item for a cohort, that cohort gets an empty allowlist (no silent fallback to the full catalog). **Evaluation**: offline metrics via rectools.metrics (MAP@k, NDCG@k, Recall@k). **Best for**: teams wanting a configurable recommendation engine with built-in experimentation and eligibility controls. |
| **[Perseus](https://github.com/perseus-ml/perseus)** [![GitHub Repo stars](https://img.shields.io/github/stars/perseus-ml/perseus?style=social&color=white)](https://github.com/perseus-ml/perseus/stargazers) | **200+** ⭐ | **Open-source Python framework for heterogeneous event sequences**—unifies clicks, views, searches, purchases, and offers with interchangeable sequence backbones and task heads (retrieval, ranking, classification, regression). **Best for**: teams with complex, multi-schema event data wanting a unified personalization framework. |
| **[VKRA Protocol](https://github.com/vkra-protocol/vkra-protocol)** [![GitHub Repo stars](https://img.shields.io/github/stars/vkra-protocol/vkra-protocol?style=social&color=white)](https://github.com/vkra-protocol/vkra-protocol/stargazers) | **50+** ⭐ | **Open-source marketing framework for contextual product matching in LLM applications**—enables monetization while maintaining user trust and conversation quality. **"Polite Ad Network" approach**: pluggable modules for presentation (product cards without modifying LLM responses), commission extraction, conversion prediction, and ranking that balances revenue with user satisfaction. **Privacy-first**: GDPR-compliant with pseudonymization and differential privacy. **Database-agnostic**: works with any vector database implementation. **SR_query metric**: measures interruption—products with SR_query below threshold (default 0.7) are filtered out to maintain conversation quality. **Best for**: developers building monetization into LLM applications who want contextual product matching without degrading the user experience. |
| **[ab (Go package)](https://github.com/alextanhongpin/core/tree/main/ab)** [![GitHub Repo stars](https://img.shields.io/github/stars/alextanhongpin/core?style=social&color=white)](https://github.com/alextanhongpin/core/stargazers) | **500+** (core repo) ⭐ | **Enhanced A/B testing and recommendation framework** (MIT). **A/B testing engine**: consistent user assignment via hash-based bucketing. **Multi-armed bandits**: epsilon-greedy, UCB, Thompson Sampling, Bayesian bandits with real-time optimization and regret analysis. **Recommendation engine**: content-based, collaborative filtering, popularity, trending, and hybrid recommendations with configurable weights. **Advanced analytics**: conversion, revenue, engagement, retention metrics; T-tests, confidence intervals, effect size; segmentation analysis. **Feature flags**: dynamic feature toggling with targeting rules and gradual rollouts. **Best for**: Go developers wanting A/B testing, bandits, and recommendations in one package. |

---

### 🌟 Additional Notable Open-Source Options

- **Flagsmith** — Open-source feature flags and remote config with analytics. Self-hosted or cloud. **Best for**: teams wanting feature flags with built-in analytics and segment targeting.
- **Eppo** — Experimentation platform with warehouse-native architecture (partially open-core). **Best for**: data teams wanting rigorous experimentation with metric guardrails.
- **StatSig** — Feature management and experimentation (generous free tier, not fully OSS). **Best for**: product teams wanting fast experiment iteration with automatic analysis.
- **Wasabi** — Lightweight A/B testing library for Node.js. **Best for**: simple server-side experiments without infrastructure.
- **Plausible Analytics** — Privacy-friendly, open-source web analytics (can be used for experiment tracking). **Best for**: teams wanting GDPR-compliant analytics without cookies.

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. **Add/edit entries** in `README.md` (follow existing format).
3. **Include**: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. **Submit PR** with a short explanation.

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Open-source experimentation requires engineering involvement**: Tools like GrowthBook, PostHog, and Unleash rely on SDKs and code integration rather than visual drag-and-drop editors. Marketing-led teams wanting no-code experimentation should evaluate AB Tasty, VWO, or Optimizely instead.
- **Adobe Target pricing is benchmark-negotiable**: Reference pricing is **$120K–$180K/year** for up to 50M impressions, but benchmark negotiated rates are **40% lower** at each tier. Requesting an Optimizely comparison during renewal typically achieves **22–32% Target renewal discounts** vs. the initial proposal.
- **Oracle Fusion Unity has a high floor and hidden effort costs**: Published list pricing starts at **~$200K/year** for 5 million profiles before sessions, activation, or services. Oracle's own Forrester study puts **internal effort at ~57% of three-year cost**—the license is the minority of the bill.
- **Bloomreach has no free tier and no per-seat pricing**: Pricing is tied to **monthly unique visitors (MUVs)** and **billable profiles**—not seats or features. Two brands of the same size pay the same regardless of team size.
- **Insider is all-inclusive at $50K–$100K+/year**: Web personalization and AI recommendations are included in the base price, unlike Salesforce Marketing Cloud where Interaction Studio is an expensive add-on—total SFMC cost often reaches **$100K–$400K+/year**.
- **AB Tasty's credits carry over**: Unused visitor credits are valid for **one year**—you can pause testing for a month and resume later. Tests suspend when credits are exhausted, but data is preserved.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Marketing-Personalization-Optimization&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Marketing-Personalization-Optimization&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Marketing-Personalization-Optimization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Marketing-Personalization-Optimization&type=date&legend=top-left)

---

## 💖 Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this project alive and growing! 🙏

---

<div align="center">

**Made for marketing technologists, growth engineers, and product teams evaluating personalization and experimentation infrastructure.**  

Let's make personalization choices more open, statistics-aware, and honestly scoped. 🚀

</div>
