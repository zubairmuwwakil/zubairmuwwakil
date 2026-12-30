## Zubair Muwwakil

I'm a computer science student at Ontario Tech, finishing a degree a car accident interrupted. I kept building the whole way through.

The clearest example started with pickleball. I was coaching at a school in Courtice, watching coaches write out schedules by hand instead of coaching, and I figured I could fix it. That turned into The Pickleball Social, now on the App Store with 32 updates since May 2026 and about 850 accounts.

I like problems where the software has to hold up for real people who never see the code.

🔭 **Currently.** Software Engineer (contract) at G2i, building Django backend services: REST APIs, background jobs, and PostgreSQL/SQL Server schema and query work, shipped through Dockerized CI.

🚀 **Shipped.** [The Pickleball Social](https://apps.apple.com/us/app/the-pickleball-social/id6759585852) on the iOS App Store, maintained through 32 App Store updates since May 2026, behind 17,000+ automated tests and seven CI workflows. Offline-first sync with version conflict resolution, player ratings, DUPR single sign-on, and Bluetooth proximity discovery.

### Start here: three projects with real code and tests

Each of these case studies starts with a quick architecture overview and links to the implementation, not just an app screenshot.

| Project | What I built | What you can inspect |
|---|---|---|
| **[The Pickleball Social](https://zubairmuwwakil.com/projects/pickleops/)** | Shipped web + iOS workflows for clubs and players | [Offline conflict handling](https://github.com/zubairmuwwakil/pickleball-session-manager/blob/main/apps/mobile/src/core/offline/offline.conflict-resolver.ts) · [Retry tests](https://github.com/zubairmuwwakil/pickleball-session-manager/blob/main/apps/mobile/src/core/offline/offline.idempotency.test.ts) |
| **[MarketLens](https://zubairmuwwakil.com/projects/marketlens/)** | Java market-data ingestion and freshness-aware APIs | [Ingestion service](https://github.com/zubairmuwwakil/marketdata/blob/main/src/main/java/com/zubairmuwwakil/marketdata/service/ingestion/IngestionService.java) · [Quote tests](https://github.com/zubairmuwwakil/marketdata/blob/main/src/test/java/com/zubairmuwwakil/marketdata/guardrails/PriceHonestyTest.java) |
| **[Inunity](https://zubairmuwwakil.com/projects/inunity/)** | Financial capture, ledger, and cross-source purchase reconciliation | [Wallet tests](https://github.com/zubairmuwwakil/MoneyTalks/blob/main/src/lib/domain/wallet/capturePayload.test.ts) · [Matching tests](https://github.com/zubairmuwwakil/MoneyTalks/blob/main/src/lib/domain/spine/purchaseMerge.test.ts) |

Also: [Looply](https://zubairmuwwakil.com/projects/looply/) for commerce and email workflows, and [MindSky](https://zubairmuwwakil.com/projects/mindsky/) for interactive graph UI work.

### What I work with

**Languages** Java · Python · TypeScript / JavaScript · Swift · C# · SQL
**Backend** Spring Boot · Django · REST APIs · OpenAPI / Swagger
**Data** PostgreSQL · SQL Server (T-SQL) · Prisma · Flyway · migrations, indexing, query tuning
**Reliability** Prometheus / Micrometer · OpenTelemetry · structured logging · idempotent reprocessing
**Ship** Docker · GitHub Actions · Vercel · Render · JUnit · integration testing

### Writing

- [Why scorekeeping had to work with no signal](https://zubairmuwwakil.com/blog/offline-first-sync-on-a-pickleball-court/). Offline-first sync, version conflict resolution, and why last-write-wins quietly corrupts data.

### Elsewhere

**Site & résumé** [zubairmuwwakil.com](https://zubairmuwwakil.com) · **LinkedIn** [/in/zubairmuwwakil](https://www.linkedin.com/in/zubairmuwwakil/) · **Email** zmuwwakil@gmail.com

**Organizations** [Echelon Community Athletics](https://echeloncommunity.ca/) (independent nonprofit I founded) · [Zemi Echelon](https://zemiechelon.com/) (software business I founded)

*Computer Science undergraduate at Ontario Tech, expected April 2028. Open to Summer 2027 internships and backend / full-stack roles in New York. Remote, hybrid, or onsite. U.S. and Canadian citizen, no sponsorship required.*
