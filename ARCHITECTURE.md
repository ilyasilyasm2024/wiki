# B1 Prüfungsvorbereitung: Architecture

| | |
|---|---|
| **Scope** | Whole workspace: frontend, affiliate app, backend API, chat server |
| **Notation** | [C4 model](https://c4model.com): Level 1 (Context), Level 2 (Containers), plus data model and runtime sequences |
| **Last verified against code** | 2026-10-24 |

**Legend (all diagrams).** Every arrow carries a label: *what it does* and the *protocol*.
Dashed boxes are trust boundaries. Dashed arrows are offline or dev-time only.

---

## 1. System context (C4 Level 1)

Who uses the system, and which external systems it depends on.

```mermaid
flowchart TB
    student(["👤 Student<br/><i>Prepares for the German B1 exam</i>"])
    influencer(["👤 Influencer<br/><i>Brings in students, earns commission</i>"])
    admin(["👤 Admin<br/><i>Manages influencers and payouts</i>"])

    b1["🟦 B1 Prüfungsvorbereitung<br/><i>Exam practice, vocabulary, notes,<br/>chat, plans, affiliate program</i>"]

    smtp["⬜ Gmail SMTP<br/><i>Transactional email</i>"]
    cloudinary["⬜ Cloudinary<br/><i>Audio storage</i>"]
    gemini["⬜ Google Gemini API<br/><i>AI suggestions and translations</i>"]
    groq["⬜ Groq Whisper<br/><i>Speech-to-text</i>"]

    student -- "Practises, saves progress, chats" --> b1
    influencer -- "Views stats, generates promo codes" --> b1
    admin -- "Creates influencers, runs payouts" --> b1

    b1 -- "Sends verification and reset emails<br/>[SMTP]" --> smtp
    b1 -- "Stores Sprechen recordings<br/>[HTTPS]" --> cloudinary
    b1 -- "Calls with the student's own key<br/>[HTTPS]" --> gemini
    b1 -. "Transcribes Hören audio at build time<br/>[HTTPS]" .-> groq

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
    class student,influencer,admin person
    class b1 system
    class smtp,cloudinary,gemini,groq external
```

---

## 2. Containers (C4 Level 2)

Each deployable unit, its technology, and how the units talk to each other.

```mermaid
flowchart TB
    student(["👤 Student"])
    influencer(["👤 Influencer / Admin"])

    subgraph browser["Browser (untrusted client)"]
        direction LR
        fe["<b>b1-ubungen-frontend-app</b><br/>[React 19, Vite, Tailwind]<br/>15 exam modules, i18n de/en/fr<br/><i>Static content: src/data, public/horen</i>"]
        aff["<b>b1-affiliate-app</b><br/>[React 19, Vite, Tailwind]<br/>Influencer dashboard and admin panel"]
    end

    subgraph server["Server side (trusted)"]
        direction LR
        api["<b>b1-ubungen-backend-app</b><br/>[Node, Express 5, Vercel serverless]<br/>REST API: auth, users, progress, vocabulary,<br/>notes, schreiben, sprechen, affiliate"]
        chat["<b>b1-chat-server</b><br/>[Node, ws]<br/>Global chat relay, in-memory only"]
        db[("<b>MongoDB Atlas</b><br/>[Mongoose 9]<br/>Users, learning data, affiliate data,<br/>rate-limit counters")]
    end

    smtp["⬜ Gmail SMTP"]
    cloudinary["⬜ Cloudinary"]
    gemini["⬜ Google Gemini"]
    groq["⬜ Groq Whisper"]

    student -- "Uses [HTTPS]" --> fe
    influencer -- "Uses [HTTPS]" --> aff

    fe -- "REST calls with Bearer JWT<br/>[HTTPS, JSON]" --> api
    fe -- "Sends and receives chat messages<br/>[WebSocket, ?token=JWT]" --> chat
    fe -- "Uploads audio, unsigned preset<br/>[HTTPS]" --> cloudinary
    fe -- "Generates text with the user's key<br/>[HTTPS]" --> gemini
    fe -. "transcribe scripts, dev only<br/>[HTTPS]" .-> groq

    aff -- "/affiliate/* with influencer JWT<br/>or x-admin-secret [HTTPS, JSON]" --> api

    api -- "Reads and writes<br/>[MongoDB wire, TLS]" --> db
    api -- "Sends email<br/>[SMTP]" --> smtp
    chat -. "Shares JWT_SECRET with the API<br/>(no network call)" .- api

    classDef person fill:#08427b,stroke:#052e56,color:#fff
    classDef container fill:#438dd5,stroke:#2e6295,color:#fff
    classDef store fill:#438dd5,stroke:#2e6295,color:#fff
    classDef external fill:#999,stroke:#6b6b6b,color:#fff
    class student,influencer person
    class fe,aff,api,chat container
    class db store
    class smtp,cloudinary,gemini,groq external
    style browser fill:none,stroke:#888,stroke-dasharray: 5 5
    style server fill:none,stroke:#888,stroke-dasharray: 5 5
```

### Container responsibilities

| Container | Owns | Deploy | Talks to |
|---|---|---|---|
| frontend-app | UI, exam content, plan limits (enforced client-side), AI calls | Vercel (SPA) | API, chat, Cloudinary, Gemini |
| affiliate-app | Influencer and admin UI | (not configured in repo) | API `/affiliate/*` |
| backend-app | Business rules, auth, persistence | Vercel serverless | MongoDB, SMTP |
| chat-server | Live chat broadcast, no history | Long-running Node process | Nobody (stateless relay) |

---

## 3. Backend components (C4 Level 3)

Inside `b1-ubungen-backend-app`: the request pipeline and the modules.

```mermaid
flowchart LR
    req(["HTTP request"])

    subgraph pipeline["Middleware pipeline (src/app.js, in order)"]
        direction TB
        m1["attachMessageCodes<br/><i>i18n codes on JSON</i>"]
        m2["connectDatabase<br/><i>503 on failure</i>"]
        m3["helmet + CORS"]
        m4["Rate limit<br/><i>700 per 15 min global<br/>10 per 15 min on /auth</i>"]
        m5["JSON body, 50 kb max"]
        m6["Strip $ and . keys<br/><i>NoSQL injection</i>"]
        m7["Strip HTML<br/><i>except /notes</i>"]
        m1 --> m2 --> m3 --> m4 --> m5 --> m6 --> m7
    end

    subgraph modules["Modules: routes → controller → service → repository → model"]
        direction TB
        auth["/auth<br/>public"]
        users["/users"]
        progress["/progress"]
        vocab["/vocabulary"]
        notes["/notes<br/><i>allowlist HTML sanitizer</i>"]
        schreiben["/schreiben"]
        sprechen["/sprechen"]
        affiliate["/affiliate<br/><i>public, influencer JWT,<br/>or admin secret</i>"]
        billing["/billing<br/><i>removed → 404</i>"]
    end

    jwt{{"authenticate<br/>Bearer JWT"}}
    err["Global error handler<br/><i>413, 400, 500 without stack</i>"]
    db[("MongoDB")]

    req --> m1
    m7 --> auth
    m7 --> affiliate
    m7 --> billing
    m7 --> jwt
    jwt --> users & progress & vocab & notes & schreiben & sprechen
    modules --> db
    modules -. "thrown errors" .-> err

    style billing fill:#eee,stroke:#c00,color:#c00,stroke-dasharray: 3 3
```

---

## 4. Data model

Collections in MongoDB. Every learning document is owned by one user and every query filters on `userId`.

```mermaid
erDiagram
    USER ||--o{ PROGRESS : "has one per module"
    USER ||--o{ VOCABULARY : owns
    USER ||--o{ NOTE : owns
    USER ||--o{ SCHREIBEN_VERSION : "writes, max 5 per task"
    USER ||--o{ SPRECHEN_RECORDING : "records, max 5 per part"
    NOTE }o--o{ NOTE : "links (text notes only)"

    INFLUENCER ||--o{ REFERRAL : "brings in"
    USER ||--o| REFERRAL : "is referred by"
    INFLUENCER ||--o{ COMMISSION : earns
    USER ||--o{ COMMISSION : "triggers by buying"
    INFLUENCER ||--o{ PROMO_CODE : "generates, max 20 per month"
    USER |o--o{ PROMO_CODE : redeems

    USER {
        ObjectId _id PK
        string username UK
        string email UK
        string password "bcrypt, select false"
        string plan "beta free silver gold platinum lifetime"
        date subscriptionExpiresAt
        string referredBy "influencer code"
        number streak
        bool isVerified
    }
    PROGRESS {
        ObjectId userId FK
        string moduleId "m1 to m15"
        mixed sections
        mixed texts
        mixed done
        array highlights
    }
    VOCABULARY {
        ObjectId userId FK
        string deutsch
        string arabic
        string beispiel
        bool isLearned
    }
    NOTE {
        ObjectId userId FK
        string type "text or tick"
        string content "sanitized HTML"
        array links "Note ids"
    }
    SCHREIBEN_VERSION {
        ObjectId userId FK
        string moduleId
        number aufgabeId
        string text "20 to 300 words"
    }
    SPRECHEN_RECORDING {
        ObjectId userId FK
        string moduleId
        string teil
        string audioUrl "Cloudinary"
        string publicId
    }
    INFLUENCER {
        ObjectId _id PK
        string email UK
        string referralCode UK
        number discountPercent
        number firstPurchaseCommission
        number renewalCommission
        number balance
    }
    REFERRAL {
        ObjectId influencerId FK
        ObjectId userId FK "unique"
        bool hasSubscribed
    }
    COMMISSION {
        ObjectId influencerId FK
        ObjectId userId FK
        number amountPaid "MAD"
        number commissionAmount
        string status "pending or paid"
        string period "YYYY-MM"
    }
    PROMO_CODE {
        string code UK "GIFT-XXXX-XXXX"
        ObjectId influencerId FK
        string plan
        number durationDays
        bool isUsed
        date expiresAt
    }
```

---

## 5. Runtime flows

### 5.1 Sign-up with referral, then login

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant FE as frontend-app
    participant API as backend-app
    participant DB as MongoDB
    participant M as Gmail SMTP

    S->>FE: Opens /signup?ref=CODE
    FE->>API: GET /affiliate/validate/CODE
    API-->>FE: valid, discountPercent
    S->>FE: Submits the form
    FE->>API: POST /auth/signup
    API->>DB: Create User (plan beta) and Referral
    API--)M: Verification email (fire and forget)
    API-->>FE: 201 ACCOUNT_CREATED
    S->>FE: Clicks the email link
    FE->>API: GET /auth/verify-email?token=
    API->>DB: isVerified = true
    S->>FE: Logs in
    FE->>API: POST /auth/login
    API->>DB: Store token, update streak
    API-->>FE: user + JWT (7 days)
    FE->>FE: localStorage.token = JWT
```

### 5.2 Influencer promo code

```mermaid
sequenceDiagram
    autonumber
    actor I as Influencer
    participant AFF as affiliate-app
    actor S as Student
    participant FE as frontend-app
    participant API as backend-app
    participant DB as MongoDB

    I->>AFF: Logs in
    AFF->>API: POST /affiliate/login
    API-->>AFF: JWT with role influencer
    I->>AFF: Generates a code
    AFF->>API: POST /affiliate/promo/generate
    API->>DB: Check monthly limit (20), create PromoCode
    API-->>AFF: GIFT-XXXX-XXXX
    I-->>S: Shares the code (outside the system)
    S->>FE: Enters the code
    FE->>API: POST /affiliate/promo/redeem (user JWT)
    API->>DB: Mark used atomically (isUsed false → true)
    API->>DB: Set user.plan and expiry, attach Referral
    API-->>FE: PROMO_ACTIVATED
```

### 5.3 Sprechen recording

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant FE as frontend-app
    participant C as Cloudinary
    participant API as backend-app
    participant DB as MongoDB

    S->>FE: Records an answer
    FE->>C: Upload audio (unsigned preset b1-sprechen)
    C-->>FE: secure_url, public_id
    FE->>API: POST /sprechen {moduleId, teil, audioUrl, publicId}
    API->>DB: Count (max 5 per part), create
    API-->>FE: 201
    Note over FE,API: On delete the API returns publicId<br/>and the browser removes the file from Cloudinary.
```

### 5.4 Global chat

```mermaid
sequenceDiagram
    autonumber
    participant FE1 as Student A browser
    participant WS as chat-server
    participant FE2 as Student B browser

    FE1->>WS: Connect ws://host?token=JWT
    WS->>WS: jwt.verify with shared JWT_SECRET
    WS-->>FE1: Welcome message
    WS-->>FE1: clientCount
    WS-->>FE2: clientCount
    FE1->>WS: text (max 200 chars)
    WS->>WS: Rate limit, 10 messages per 30 s
    WS-->>FE1: Broadcast with verified username
    WS-->>FE2: Broadcast with verified username
    Note over WS: No persistence. Messages are lost on restart.
```

---

## 6. Cross-cutting decisions

| Concern | Decision | Where |
|---|---|---|
| Authentication | Stateless JWT, HS256, 7 days, one secret shared by API and chat server | `auth.service.js`, `chat-server/index.js` |
| Authorization | Ownership by `userId` filter on every query. Influencer role in the JWT. Admin by static header secret | repositories, `influencer.middleware.js`, `admin.middleware.js` |
| i18n | API returns English text plus a stable `code`. Clients translate the code | `messageCodes.js`, `frontend/src/repositories/api.ts` |
| Serverless DB | Connection promise cached on `globalThis`, pool size 10 | `config/database.js` |
| Rate limiting | Counters in MongoDB (shared across serverless instances) | `mongoRateLimitStore.js` |
| AI cost | The user brings their own Gemini key. It stays in the browser | `frontend/src/services/ai.ts` |
| Media | Audio never passes through the API. Only metadata is stored | `sprechen` module |

## 7. Known risks and gaps

| # | Risk | Impact |
|---|---|---|
| 1 | Plan limits are enforced only in the frontend | A user can bypass limits by calling the API directly |
| 2 | No payment path (billing removed). Frontend `repositories/billing.ts` still calls `/billing` | Checkout UI receives 404. Commissions are only recorded on the dev-only subscribe path |
| 3 | Chat server listens on hard-coded port 3000. Frontend defaults to `ws://localhost:4000` | Local chat fails without `VITE_CHAT_WS_URL`. Port clash with the API locally |
| 4 | Chat server is a single in-memory process | Cannot scale horizontally. No message history |
| 5 | Cloudinary upload uses an unsigned preset from the browser | Anyone with the preset name can upload |
| 6 | `/auth/logout` takes `userId` from the body without a JWT | Anyone can mark another user as disconnected |
| 7 | Single static admin secret | No audit trail, no per-admin revocation |
