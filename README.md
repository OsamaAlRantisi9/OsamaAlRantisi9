# Hi, I'm Osama 👋

**Full-stack developer from Amman, Jordan.** I take products from idea to production — APIs, web apps, mobile apps, and the operations that keep them running.

### 🦷 What I've shipped
**[Dirs](https://dirsapp.com)** — a healthtech platform connecting dental students with patients at university clinics. I co-founded it and built it solo, end to end: Node.js/Express API, React web app, React Native mobile app, multi-tenant admin console, AI-assisted case intake, real-time chat, and Apple In-App Purchases verified on the server. Live at [dirsapp.com](https://dirsapp.com).

→ [Read the case study](https://github.com/OsamaAlRantisi9/dirs)

### 🧪 Projects
- **[kalimat](https://github.com/OsamaAlRantisi9/kalimat)** ([live](https://kalimat-ddd34.web.app)): Arabic vocabulary flashcards for learners of Levantine and FusHa, with spaced repetition, a light/dark toggle that remembers the learner's choice, a Start over button that resets progress in one batch, an admin panel, and Firestore security rules that check ownership and validate every write. Built with React, SASS and Firebase.
- **[kalimat-tests](https://github.com/OsamaAlRantisi9/kalimat-tests)**: a learning project in Playwright and TypeScript: 88 automated tests for Kalimat, in the browser (desktop and phone screens) and on the database rules. They found two real bugs, now fixed, and caught all 26 changes I made to break the app on purpose. Includes the test cases and the bug reports.
- **[whatsapp-inbox-api](https://github.com/OsamaAlRantisi9/whatsapp-inbox-api)**: a learning project in Node.js, TypeScript, PostgreSQL and Redis: it receives signed WhatsApp webhooks, saves each message once and sorts it in a background worker with a language model, or with keywords when the model fails. 58 tests, and CI starts the whole system with Docker Compose.
- **[dirs-booking-api](https://github.com/OsamaAlRantisi9/dirs-booking-api)**: the booking core of Dirs rebuilt in C# with ASP.NET Core 8, EF Core and SQL Server. One conditional update claims a slot and a filtered unique index backs it up, so two patients can never book the same slot; integration tests fire 20 parallel bookings at one slot.
- **[therapy-booking-api](https://github.com/OsamaAlRantisi9/therapy-booking-api)**: a Laravel API for booking therapy sessions, with race-safe booking, payment webhooks verified by HMAC and applied exactly once, and unpaid bookings that expire on their own. CI runs the tests on SQLite and MySQL 8.
- **[loyalty-stamps-api](https://github.com/OsamaAlRantisi9/loyalty-stamps-api)**: a learning project in Java 21 and Spring Boot: digital stamp cards for shops. One receipt counts once and one full card gives one reward, even when 20 requests arrive together. CI runs the tests on H2 and MySQL 8.
- **[masroofi-flutter](https://github.com/OsamaAlRantisi9/masroofi-flutter)**: a learning project in Flutter and Dart: an expense tracker for one device, in Arabic (right to left) and English, with every text in ARB files. It accepts Arabic digits, refuses unclear amounts, saves changes in order and can undo a delete. CI runs 48 tests and builds the Android app.
- **[rag-eval-bilingual](https://github.com/OsamaAlRantisi9/rag-eval-bilingual)**: a learning project in Python that scores question answering over Arabic and English documents: finding the right passage, answering from it, refusing when there is no answer, and ignoring instructions planted in the text. BM25 search from scratch, pytest, no model needed to run it.
- **[gitops-platform](https://github.com/OsamaAlRantisi9/gitops-platform)**: a containerized API delivered through CI/CD and GitOps, with a hardened Docker image, Kubernetes + Kustomize overlays, and GitHub Actions running Trivy, gitleaks, SBOM generation and automatic promotion to staging.
- **[sql-inventory-orders](https://github.com/OsamaAlRantisi9/sql-inventory-orders)**: a SQL Server inventory and sales-order database with concurrency-safe stored procedures, tests and a verified backup/restore.

### 🛠 What I work with
- **Backend:** Node.js · Express · Socket.io · RESTful APIs · JWT
- **Databases:** MongoDB · SQL Server (T-SQL, stored procedures, transactions) · Cloud Firestore
- **Frontend:** React · Vite · Redux Toolkit · SASS · RTL & Arabic/English i18n
- **Firebase:** Authentication · Firestore security rules · Hosting
- **Testing:** Jest · Supertest · Vitest · node:test · Postman
- **Mobile:** React Native · Expo · EAS · Apple In-App Purchase
- **Services:** Cloudinary (media) · Brevo (email)
- **Team work and tools:** Agile · Jira · code reviews · Git · Visual Studio
- **AI in Dirs:** LLM API in production (schema-validated output, timeouts, fallbacks)
- **AI tools I use:** Claude Code and ChatGPT, every day. I check their output with tests and review before I ship it.
- **DevOps:** Docker · Kubernetes · Kustomize · GitHub Actions · Trivy · Render · automated backups with restore testing
- **Also:** Java · C++ (OOP, from university) · Excel
- **Learning now:** PostgreSQL · Redis (BullMQ) · Playwright · Java (Spring Boot) · Flutter (Dart) · Python (FastAPI) · Angular · Argo CD · Terraform · Google Cloud (GKE) · C# · ASP.NET Core

### 📫 Reach me
[LinkedIn](https://www.linkedin.com/in/osama-alrantisi-a605b5241) · osama1492003@gmail.com · Open to junior full-stack, backend, mobile and DevOps roles
