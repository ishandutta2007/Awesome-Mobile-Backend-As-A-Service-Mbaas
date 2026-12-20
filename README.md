<p align="center">
  <img src="assets/banner.svg" alt="Awesome Mobile Backend as a Service (MBaaS) Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas?style=flat-square&color=gold" alt="Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📱 Awesome Mobile Backend as a Service (MBaaS)

## 🚀 Top Mobile Backend as a Service (MBaaS) Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Mobile Auth, Real-Time Databases, Push Notifications, File Storage & Serverless Edge Functions*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Backend as a Service (MBaaS)**. These platforms provide mobile developers (iOS, Android, Flutter, React Native, Kotlin Multiplatform, and Unity) with ready-to-use backend infrastructure—including user authentication and OAuth/passkeys, real-time databases, offline sync, push notifications, object/file storage, and serverless cloud functions—eliminating boilerplate server setup.

**Examples** include Oracle Mobile Cloud Service, Firebase, Supabase, AWS Amplify, Appwrite, Back4App, Parse, Progress Kinvey, OneSignal, and Backendless.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosted Firebase/Supabase alternatives (Supabase, PocketBase, Appwrite, Nhost, Parse Server, Directus), instant GraphQL/REST engines (Hasura, PostgREST), and self-hosted mobile push notification servers (Novu, ntfy, Gotify, Gorush) — ideal for mobile developers, indie hackers, and platform engineers building vendor-independent mobile backends.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global Mobile Backend as a Service (MBaaS) market is estimated at **$11.2 billion to $12.61 billion in 2026** (up from ~$10.15B–$11.31B in 2025), growing at a steady **10%–11% CAGR** driven by serverless adoption, AI-assisted app generation, and 5G edge workloads. Market concentration is **moderately concentrated** at the top—where hyperscalers like **Google (Firebase)** and **AWS (Amplify)** command significant enterprise share—while the broader ecosystem is **increasingly fragmented** by fast-growing open-source and specialized challengers such as **Supabase, Appwrite, Back4App, and Backendless**.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by company size (revenue / valuation, descending).*

| Platform | Description | Starting Paid Tier | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Amplify](https://aws.amazon.com/amplify/)** | Full-stack mobile & web platform integrating Cognito auth, AppSync GraphQL/offline sync, S3 storage, and Lambda functions. | **$15/mo** (Amplify Fullstack Pro) or pay-as-you-go ($0.01/build min, $0.15/GB served) | **Forever Free (Basic):** 25 apps, 100 GB CDN transfer/mo, 1M CDN requests/mo, 1 GB Postgres DB (pauses after 7 days inactivity) | **~$100B+ ARR** (Amazon Web Services) |
| **[Firebase (Google)](https://firebase.google.com/)** | Comprehensive mobile & web platform offering Auth, Cloud Firestore, Realtime Database, Cloud Functions, FCM push, and Storage. | **Blaze (Pay-as-you-go):** Starts at $0 base + $0.06/100K Firestore reads, $0.18/100K writes | **Forever Free (Spark):** 50K MAU Auth, 1 GiB Firestore (50K reads/20K writes per day), 1 GB RTDB (100 concurrent), unlimited FCM | **~$40B+ ARR** (Google Cloud / Alphabet) |
| **[Oracle Mobile Cloud Service](https://www.oracle.com/cloud/)** | Enterprise mobile backend platform providing mobile APIs, push notifications, offline sync, location services, and enterprise connectors. | **Pay-As-You-Go:** Starts at ~$0.05–$0.15/GB egress & ~$0.03/vCPU-hr on OCI | **30-Day Free Trial:** $300 USD cloud credits for 30 days (plus OCI Always Free compute/Autonomous DB, no standalone free MCS) | **~$53B+ Annual Revenue** (Oracle Corp.) |
| **[Supabase Cloud](https://supabase.com/)** | Managed open-source PostgreSQL platform providing instant REST/GraphQL APIs, Auth, Realtime subscriptions, Storage, and Edge Functions. | **$25/mo** (Pro Plan: 8 GB DB, 100 GB storage, 100K MAU) | **Forever Free:** 2 projects, 500 MB DB, 1 GB storage, 50K MAU, 5 GB egress/mo, 500K Edge Function invocations (pauses after 7 days inactivity) | **$10.5B Valuation** (~$170M–$250M+ est. ARR) |
| **[Progress Kinvey](https://www.progress.com/kinvey)** | Enterprise serverless mobile backend offering rapid app data integration, identity management, offline caching, and HIPAA-ready hosting. | **$2,500/yr** (Starter bundle for ISVs/startups, 2,500–10,000 users) | **Sales-Assisted Free Trial:** Time-limited sandbox evaluation coordinated via Progress Kinvey Sales (no permanent free tier) | **~$700M+ Annual Revenue** (Progress Software) |
| **[OneSignal](https://onesignal.com/)** | Customer engagement and mobile push notification platform supporting iOS APNs, Android FCM, in-app messaging, and Live Activities. | **$19/mo** (Growth Plan + ~$0.012 per additional mobile MAU) | **Forever Free:** 1,000 mobile push/in-app MAU per org, 10,000 web push subscribers/send, 10,000 emails/mo | **~$21M–$25M+ Est. Annual Revenue** ($34M raised) |
| **[Appwrite Cloud](https://appwrite.io/)** | Managed end-to-end BaaS offering auth, databases, storage, serverless functions, and realtime APIs for Flutter, Apple, Android, and React Native. | **$15/mo** (Pro Plan per org member) | **Forever Free:** 2 projects, 75K MAU, 500K DB reads & 250K writes/mo, 2 GB storage, 5 GB bandwidth, 750K function executions (pauses after 7 days inactivity) | **~$1M–$10M Est. Annual Revenue** ($37M raised) |
| **[Backendless](https://backendless.com/)** | Visual no-code/low-code mobile backend combining a real-time database, user management, codeless business logic, and push notifications. | **$15/mo** (Scale Plan) | **Forever Free (Springboard):** 50 API req/min, 20 DB tables, 15,000 DB objects, 1 GB file storage, unlimited developer seats | **~$2.9M–$3.7M Est. Annual Revenue** |
| **[Back4App](https://www.back4app.com/)** | Low-code managed backend built on open-source Parse Server delivering relational/NoSQL data modeling, GraphQL/REST APIs, and push notifications. | **$15/mo** (MVP Plan) | **Forever Free:** 5 apps, 25,000 API requests/mo, 250 MB DB storage, 1 GB file storage, 1 GB data transfer/mo | **~$1.4M Est. Annual Revenue** ($3.1M raised) |
| **[Parse Platform (Managed Hosts)](https://parseplatform.org/)** | Enterprise-proven mobile backend ecosystem supported across multiple managed cloud hosts with native iOS, Android, Flutter, and React Native SDKs. | **$15/mo** (via managed hosts like Back4App) | **Forever Free (via hosts):** 25,000 API req/mo, 250 MB DB, 1 GB storage on Back4App free tier | **Community Ecosystem** (Host-dependent, e.g., Back4App ~$1.4M rev) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub stars (descending).*

- **[Supabase (`supabase/supabase`)](https://github.com/supabase/supabase)** [![GitHub stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Apache-2.0 open-source Firebase alternative built on PostgreSQL with GoTrue Auth, PostgREST, Realtime WebSockets, S3-compatible Storage, and official Swift, Kotlin, Flutter, and React Native SDKs.

- **[Strapi (`strapi/strapi`)](https://github.com/strapi/strapi)** [![GitHub stars](https://img.shields.io/github/stars/strapi/strapi?style=social&color=white)](https://github.com/strapi/strapi/stargazers)  
  Self-hosted headless CMS and API backend with JWT auth, media library, and REST/GraphQL endpoints for content-driven mobile apps.

- **[PocketBase (`pocketbase/pocketbase`)](https://github.com/pocketbase/pocketbase)** [![GitHub stars](https://img.shields.io/github/stars/pocketbase/pocketbase?style=social&color=white)](https://github.com/pocketbase/pocketbase/stargazers)  
  MIT-licensed open-source backend in a single Go binary featuring embedded SQLite (with WAL mode), real-time subscriptions, file storage, auth, and an admin dashboard.

- **[Appwrite (`appwrite/appwrite`)](https://github.com/appwrite/appwrite)** [![GitHub stars](https://img.shields.io/github/stars/appwrite/appwrite?style=social&color=white)](https://github.com/appwrite/appwrite/stargazers)  
  BSD-3-Clause self-hosted backend server packaged as Docker microservices providing 30+ login methods, databases, storage, messaging/push, and isolated serverless functions.

- **[Novu (`novuhq/novu`)](https://github.com/novuhq/novu)** [![GitHub stars](https://img.shields.io/github/stars/novuhq/novu?style=social&color=white)](https://github.com/novuhq/novu/stargazers)  
  Open-source notification infrastructure orchestrating mobile push (FCM, APNs, Expo), in-app notification feeds, SMS, and email from a unified API.

- **[Directus (`directus/directus`)](https://github.com/directus/directus)** [![GitHub stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  Open-source composable data platform wrapping any SQL database with instant REST/GraphQL APIs, granular RBAC, auth, file assets, and webhooks for mobile apps.

- **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management (IAM) server delivering OAuth 2.0, OpenID Connect, social login, passkeys, and SSO for mobile applications.

- **[ntfy (`binwiederhier/ntfy`)](https://github.com/binwiederhier/ntfy)** [![GitHub stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social&color=white)](https://github.com/binwiederhier/ntfy/stargazers)  
  HTTP-based pub-sub push notification server with open-source Android and iOS clients enabling lightweight mobile push alerts without proprietary brokers.

- **[Hasura GraphQL Engine (`hasura/graphql-engine`)](https://github.com/hasura/graphql-engine)** [![GitHub stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  High-performance open-source engine generating instant, real-time GraphQL and REST APIs with fine-grained row/column permissions over PostgreSQL and SQL databases.

- **[PostgREST (`PostgREST/postgrest`)](https://github.com/PostgREST/postgrest)** [![GitHub stars](https://img.shields.io/github/stars/PostgREST/postgrest?style=social&color=white)](https://github.com/PostgREST/postgrest/stargazers)  
  Standalone open-source web server turning any PostgreSQL database directly into a fast, schema-driven RESTful API with JWT authentication.

- **[Parse Server (`parse-community/parse-server`)](https://github.com/parse-community/parse-server)** [![GitHub stars](https://img.shields.io/github/stars/parse-community/parse-server?style=social&color=white)](https://github.com/parse-community/parse-server/stargazers)  
  Battle-tested open-source Node.js/Express backend originally created at Facebook supporting MongoDB/PostgreSQL, LiveQueries, push adapters, and native mobile SDKs.

- **[Gotify (`gotify/server`)](https://github.com/gotify/server)** [![GitHub stars](https://img.shields.io/github/stars/gotify/server?style=social&color=white)](https://github.com/gotify/server/stargazers)  
  Self-hosted open-source push notification server with WebSocket delivery, REST APIs, and an official open-source Android client.

- **[SuperTokens (`supertokens/supertokens-core`)](https://github.com/supertokens/supertokens-core)** [![GitHub stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers)  
  Open-source authentication solution supporting email/password, social login, passwordless, and session management for mobile and web apps.

- **[FeathersJS (`feathersjs/feathers`)](https://github.com/feathersjs/feathers)** [![GitHub stars](https://img.shields.io/github/stars/feathersjs/feathers?style=social&color=white)](https://github.com/feathersjs/feathers/stargazers)  
  Lightweight Node.js/TypeScript microservice and real-time REST/WebSocket API framework for mobile clients.

- **[Ory Kratos (`ory/kratos`)](https://github.com/ory/kratos)** [![GitHub stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native open-source headless identity and user management server engineered for native iOS, Android, and cross-platform mobile auth flows.

- **[Nakama (`heroiclabs/nakama`)](https://github.com/heroiclabs/nakama)** [![GitHub stars](https://img.shields.io/github/stars/heroiclabs/nakama?style=social&color=white)](https://github.com/heroiclabs/nakama/stargazers)  
  Apache-2.0 distributed social and real-time backend server written in Go for mobile games and interactive apps with native Unity, Swift, Kotlin, and Godot SDKs.

- **[InsForge (`InsForge/InsForge`)](https://github.com/InsForge/InsForge)** [![GitHub stars](https://img.shields.io/github/stars/InsForge/InsForge?style=social&color=white)](https://github.com/InsForge/InsForge/stargazers)  
  Open-source agent-native backend-as-a-service built on PostgreSQL exposing auth, database, storage, and edge functions via REST APIs and MCP for AI-assisted app development.

- **[Convex Open-Source Backend (`get-convex/convex-backend`)](https://github.com/get-convex/convex-backend)** [![GitHub stars](https://img.shields.io/github/stars/get-convex/convex-backend?style=social&color=white)](https://github.com/get-convex/convex-backend/stargazers)  
  Self-hostable reactive TypeScript backend with end-to-end type safety and real-time sync.

- **[ElectricSQL (`electric-sql/electric`)](https://github.com/electric-sql/electric)** [![GitHub stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers)  
  Postgres sync engine enabling local-first, offline-capable mobile apps with reactive SQLite/client-side state synchronization.

- **[Nhost (`nhost/nhost`)](https://github.com/nhost/nhost)** [![GitHub stars](https://img.shields.io/github/stars/nhost/nhost?style=social&color=white)](https://github.com/nhost/nhost/stargazers)  
  Open-source GraphQL-first Firebase alternative combining PostgreSQL, Hasura GraphQL Engine, Auth, Storage, and Serverless Functions with TypeScript/React Native/Flutter SDKs.

- **[Gorush (`appleboy/gorush`)](https://github.com/appleboy/gorush)** [![GitHub stars](https://img.shields.io/github/stars/appleboy/gorush?style=social&color=white)](https://github.com/appleboy/gorush/stargazers)  
  High-concurrency Go push notification micro-server supporting APNs (iOS) and FCM (Android).

- **[TrailBase (`trailbaseio/trailbase`)](https://github.com/trailbaseio/trailbase)** [![GitHub stars](https://img.shields.io/github/stars/trailbaseio/trailbase?style=social&color=white)](https://github.com/trailbaseio/trailbase/stargazers)  
  Blazingly fast, single-executable open-source application server written in Rust + SQLite + V8 delivering sub-millisecond REST APIs, auth, realtime, and admin UI.

- **[Kuzzle (`kuzzleio/kuzzle`)](https://github.com/kuzzleio/kuzzle)** [![GitHub stars](https://img.shields.io/github/stars/kuzzleio/kuzzle?style=social&color=white)](https://github.com/kuzzleio/kuzzle/stargazers)  
  Open-source, real-time backend platform offering multi-protocol APIs (REST, WebSocket, MQTT), geofencing, pub/sub, and mobile SDKs.

- **[AirNotifier (`airnotifier/airnotifier`)](https://github.com/airnotifier/airnotifier)** [![GitHub stars](https://img.shields.io/github/stars/airnotifier/airnotifier?style=social&color=white)](https://github.com/airnotifier/airnotifier/stargazers)  
  Open-source Python push notification server routing messages to Apple Push Notification service (APNs) and Firebase Cloud Messaging (FCM).

**💡 Frameworks for building custom systems**: Combine **Supabase** or **Appwrite** (or **PocketBase** for single-node apps) with **Keycloak / Ory Kratos / SuperTokens** (for enterprise IAM), **Novu / Gorush** (for APNs/FCM push notifications), and **ElectricSQL** (for offline SQLite sync) for a complete, zero-lock-in MBaaS stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Backend-As-A-Service-Mbaas&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Mobile Backend as a Service (MBaaS)**! 🙏  
If this curated list helped you discover the right backend for your mobile app, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with fellow mobile developers and indie hackers
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile Backend as a Service (MBaaS) platforms storing user credentials, personal data, or push tokens must enforce Row-Level Security (RLS), TLS 1.3, OAuth2 PKCE flows, and compliance with GDPR, CCPA, HIPAA, and Apple/Google store privacy policies.
