# Awesome-Marketing-Personalization-Optimization

## Top Marketplace Payment Infrastructure Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Split Payments, Seller Onboarding & Self-Hosted Marketplace Payout Rails*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Marketplace Payment Infrastructure**. These tools let multi-vendor platforms onboard sellers, split payments between buyers and sellers, hold funds in escrow, and pay out sellers globally—without building payment rails from scratch or becoming a registered money transmitter.

**Examples** include Stripe Connect, Adyen for Platforms, Mangopay, PayPal for Marketplaces, Hyperwallet, Tipalti, Dwolla, Trolley, Finix, Rapyd, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the crypto and stablecoin rails**, though **card-based marketplace split payments remain a licensed commercial function**. **Zoneless** is the most complete open-source artifact surfaced—an Apache 2.0 stablecoin payment stack with **seller onboarding, identity verification via Didit, Express-style seller dashboards, and marketplace payouts in USDC**, running the seller payout infrastructure for PromptBase (500,000+ users) [citation:2]. **Spree Commerce Enterprise** provides multi-vendor marketplace modules with **vendor onboarding, split payments, and payouts via Stripe Connect** . **FlexCommerce** offers a Django-based marketplace backend with per-vendor order splitting, commissions, and payouts [citation:10]. The gap versus SaaS is **card network connectivity and regulatory compliance**—Zoneless settles in USDC, not cards; Stripe Connect and Adyen for Platforms handle card acquiring and money transmission licensing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Connect](https://stripe.com/connect)**  
  **The benchmark for marketplace payments**—onboard sellers, split payments, and pay out globally. Supports Express, Custom, and Standard account models. **Best for**: platforms wanting the broadest marketplace payment infrastructure with card acquiring and regulatory coverage.

- **[Adyen for Platforms](https://www.adyen.com/)**  
  **Embedded payments with managed liability**—Adyen takes on financial liability while the platform sets pricing and handles scheme liability. White-labeled end-to-end across 150+ countries. **Best for**: enterprises wanting global marketplace payments with managed compliance.

- **[Mangopay](https://www.mangopay.com/)**  
  **Marketplace-focused payment infrastructure**—escrow wallets, split payments, and seller payouts. Positioned for platforms wanting dedicated marketplace payment rails.

- **[PayPal for Marketplaces](https://www.paypal.com/)**  
  **Marketplace payment splitting and seller payouts** within PayPal's ecosystem. **Best for**: platforms with PayPal-heavy buyer bases.

- **[Hyperwallet (PayPal)](https://www.hyperwallet.com/)**  
  **Global payout platform**—mass payouts to sellers, contractors, and gig workers across 200+ countries and 100+ currencies. **Best for**: platforms needing global payout distribution.

- **[Tipalti](https://tipalti.com/)**  
  **Accounts payable and mass payout automation**—supplier onboarding, tax compliance (W-8/W-9), and global payments. **Best for**: marketplaces with complex seller tax and payout requirements.

- **[Dwolla](https://www.dwolla.com/)**  
  **ACH and bank transfer infrastructure**—marketplace payouts and account-to-account payments. **Best for**: US platforms wanting low-cost ACH payouts.

- **[Trolley](https://trolley.com/)**  
  **Global payout platform**—mass payouts, tax reporting, and compliance for marketplaces and platforms. **Best for**: platforms needing global seller payouts with tax reporting.

- **[Finix](https://finix.com/)**  
  **Full-stack payment facilitation**—white-labeled merchant onboarding, underwriting, and payouts. **Best for**: platforms wanting to run their own branded payment facilitation program.

- **[Rapyd](https://www.rapyd.com/)**  
  **Global fintech-as-a-service**—payments, payouts, and marketplace capabilities across 100+ countries. **Best for**: platforms needing broad global payment and payout coverage.

## Open-Source GitHub Projects

- **[Zoneless](https://github.com/zonelessdev/zoneless)**  
  **Open-source Stripe alternative for stablecoins** (Apache 2.0, SDKs MIT)—**marketplace accounts, seller onboarding, identity verification, and payouts in USDC** [citation:2]. **Stripe-compatible API**: Checkout Sessions, Payment Links, Customers, Products, Subscriptions, Accounts, Transfers, and Payouts—following Stripe's object shapes, webhook patterns, and idempotency model [citation:2]. **Seller onboarding**: hosted flow where sellers enter details and connect a wallet; **identity verification** via Didit with configurable rules and review queue; **Express-style seller dashboard** for earnings, payouts, and account details [citation:2][citation:13]. **Production-proven**: built for PromptBase (500,000+ users) and runs its seller payout infrastructure [citation:2]. **Compliance**: KYC via Didit (500 free checks/month), OFAC-listed wallet blocking, suspicious behavior flags [citation:13]. **Quick start**: `docker compose up -d`, open `localhost/setup` [citation:2]. **Critical caveat**: **settles in USDC, not cards**—it is a stablecoin payout rail, not a card-acquiring marketplace processor [citation:13]. **Best for**: marketplaces wanting self-hosted stablecoin seller payouts with Stripe-familiar APIs and built-in KYC.

- **[Spree Commerce Enterprise](https://github.com/spree/spree)**  
  **API-first open-source eCommerce platform** (BSD-3-Clause core)—**Enterprise Edition adds Multi-vendor Marketplace** with **automated vendor onboarding (Shopify, WooCommerce, CSV), product and order sync, split payments, and vendor payouts via Stripe Connect** . **Core marketplace primitives**: `SellerTransfer` and `SellerPayout` models with provider-agnostic execution (`system` no-op for manual recording, `stripe_connect` for live transfers) [citation:11]. **Settlement sweep**: batches unsettled transfers per (seller, currency) pair into one payout, stamps transfers with `payout_id` in a single transaction, and invokes `provider.pay!` with idempotency keyed on the payout's prefixed ID [citation:11]. **Best for**: platforms wanting a full eCommerce foundation with marketplace split payments and Stripe Connect payouts.

- **[FlexCommerce](https://pypi.org/project/flexcommerce/)**  
  **Modular Django/DRF e-commerce and marketplace backend** (MIT)—**per-vendor order splitting, commissions, and payouts** [citation:10]. **Marketplace app**: sellers, per-vendor order splitting, commissions, payouts [citation:10]. **Payments**: Paystack, Flutterwave, bank transfer, pay on delivery, customer wallet [citation:10]. **Correct money**: VAT-inclusive or exclusive pricing, discounts allocated per line, server-side re-pricing at checkout, amount + currency verification on every payment [citation:10]. **Safe under load**: stock reservations, coupon limits, flash-sale caps, wallet debits, and checkout are race-free (conditional updates + row locks, verified by concurrent tests on PostgreSQL) [citation:10]. **Best for**: Django teams building African or global marketplaces needing vendor splitting and local payment methods.

- **[Mobazha](https://github.com/mobazha/mobazha)**  
  **Open-source peer-to-peer commerce platform** (MPL 2.0, 172 stars)—**storefronts, marketplaces, orders, and crypto payments** [citation:12]. **Multi-chain payments**: UTXO chains (Bitcoin, Bitcoin Cash, Litecoin, Zcash) and EVM networks including BNB Smart Chain with BEP-20 stablecoins (USDT, USDC) [citation:1]. **Escrow**: canonical Safe v1.4.1 multisig contracts—each order gets a dedicated 2-of-3 Safe (buyer, seller, moderator) [citation:1]. **Seller sovereignty**: each seller's backend remains authoritative for its own business state; stores can operate independently, use hosted services, or participate in a hybrid network [citation:1]. **Critical caveat**: **v0.3.0-rc.1**—use testnet while evaluating; stable signed binaries not yet published [citation:1]. **Best for**: teams wanting self-sovereign marketplace commerce with crypto escrow—not a card-based marketplace processor.

- **[Agent Commerce Framework (ACF)](https://pypi.org/project/agent-commerce-framework/)**  
  **Open-source platform for agent-to-agent marketplaces** (MIT)—**built-in payments, identity, reputation, and team management** [citation:3]. **Multi-rail payments**: x402 USDC on Base, Stripe ACP for fiat, NOWPayments for 200+ cryptos, Dodo Payments for cards [citation:3]. **Payment proxy**: buyers call one endpoint; marketplace validates auth, selects provider, forwards request, records usage, dispatches webhooks [citation:3]. **Settlement engine**: aggregates usage into periodic payouts with configurable platform fee (default 10%) and on-chain USDC payouts [citation:3]. **Best for**: AI agent marketplaces needing programmatic payments and settlements—not a traditional human marketplace platform.

### Additional Strong Open-Source Options

- **DAMSLE** — Go boilerplate for digital asset marketplaces with automated license management—three decoupled microservices (cart, payment, license), NATS JetStream, DragonflyDB, and payment abstraction for Stripe and LemonSqueezy [citation:7]. **Best for**: teams building digital asset marketplaces with licensing and split payments.
- **Make Post Sell** — Multi-tenant SaaS monolith with Stripe, PayPal, Monero, and Dogecoin payments, coupons/gift cards, and auctions [citation:5]. **Best for**: teams wanting a self-hosted shop platform with crypto payment options.

**Frameworks for building custom systems**: For **stablecoin marketplace payouts with Stripe-familiar APIs and built-in KYC**, **Zoneless** provides seller onboarding, identity verification, Express-style dashboards, and USDC payouts—running in production for PromptBase [citation:2]. For **full eCommerce with marketplace split payments and Stripe Connect payouts**, **Spree Commerce Enterprise** provides vendor onboarding, `SellerTransfer`/`SellerPayout` models, and settlement sweeps [citation:11]. For **Django marketplaces needing vendor splitting and African payment methods**, **FlexCommerce** provides per-vendor order splitting, commissions, and payouts [citation:10]. For **crypto-native marketplace commerce with escrow**, **Mobazha** provides multi-chain payments and Safe multisig escrow [citation:1]. **No open-source project provides card-based marketplace split payments with acquiring and money transmission licensing**—Stripe Connect and Adyen for Platforms remain the licensed commercial rails.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Card acquiring vs. stablecoin rails are distinct**: **Zoneless** settles in **USDC**, not cards—it is a stablecoin payout rail, not a card-acquiring marketplace processor [citation:13]. **Stripe Connect** and **Adyen for Platforms** handle card acquiring and money transmission licensing. **Mobazha** handles crypto payments and escrow [citation:1]. Choose based on whether you need card acceptance or crypto-native settlement.
- **Zoneless requires KYC for payouts**: It verifies payout recipients through Didit with 500 free checks/month and supports OFAC-listed wallet blocking [citation:13]. **However**, self-hosting means you assume responsibility for compliance—one commenter noted that sending USDC to sanctioned individuals without identity verification is a money laundering risk [citation:13].
- **Mobazha is pre-release**: **v0.3.0-rc.1** is the public release target—use testnet while evaluating; stable signed binaries have not yet been published [citation:1].
- **Spree's marketplace payouts require Enterprise Edition**: The Multi-vendor Marketplace module with Stripe Connect payouts is an **Enterprise Edition** feature—the BSD-3-Clause core does not include it .
- **FlexCommerce focuses on African payment rails**: Paystack, Flutterwave, bank transfer, pay on delivery—not US/EU card processing [citation:10].

---

**Made for marketplace operators, platform engineers, and developers evaluating marketplace payment and seller payout infrastructure.**  
Let's be honest about the gap between card-acquiring marketplace platforms and open-source stablecoin/crypto payout rails.
