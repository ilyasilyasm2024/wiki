# b1-frontend and b1-backend communication

## Legend

```mermaid
flowchart LR
    subgraph legend["Legend"]
        direction LR
        r["Frontend repository function"]:::repo
        c["Backend controller method"]:::ctrl
        d["Direct api call, bypasses repository"]:::bad
        u["Backend endpoint not called by frontend"]:::unused
        x["Removed"]:::removed
        r -- "METHOD /path 🔒 JWT · 🌐 public" --> c
    end

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef bad fill:#d1242f,stroke:#a40e26,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
    classDef removed fill:#eee,stroke:#c00,color:#c00,stroke-dasharray: 3 3
```

## 1. Layers

```mermaid
flowchart LR
    subgraph FE["b1-ubungen-frontend-app"]
        direction TB
        ui["Presentation · views<br/>presentation/pages, layout, components"]
        state["Presentation · state<br/>presentation/hooks/use*.tsx"]
        svc["Service layer<br/>services/*.ts<br/><i>business rules: plans, limits,<br/>notes links/order, mapping</i>"]
        repo["Repository layer<br/>repositories/*.ts<br/><i>HTTP, Cloudinary, localStore</i>"]
        http["HTTP client<br/>repositories/api.ts<br/><i>VITE_API_URL · Bearer JWT · error codes</i>"]
        ui --> state --> svc --> repo --> http
    end

    subgraph BE["b1-ubungen-backend-app"]
        direction TB
        pipe["src/app.js pipeline<br/><i>codes · DB · CORS · rate limit · sanitize</i>"]
        jwt{{"authenticate<br/>Bearer JWT"}}
        mod["src/modules/&lt;name&gt;<br/>routes → controller → service → repository → model"]
        db[("MongoDB")]
        pipe --> jwt --> mod --> db
        pipe -- "/auth, /affiliate" --> mod
    end

    http -- "HTTPS · JSON" --> pipe

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef svc fill:#8250df,stroke:#6639ba,color:#fff
    class repo,http repo
    class svc svc
```

## 2. Overview: repository → backend module

```mermaid
flowchart LR
    subgraph FE["Frontend repository layer"]
        direction TB
        fauth["repositories/auth.ts"]:::repo
        faff["repositories/affiliate.ts"]:::repo
        fuser["repositories/user.ts"]:::repo
        fprog["repositories/progress.ts"]:::repo
        fvoc["repositories/vocabulary.ts"]:::repo
        fnotes["repositories/notes.ts"]:::repo
        fsch["repositories/schreiben.ts"]:::repo
        fspr["repositories/sprechen.ts"]:::repo
        fbill["repositories/billing.ts"]:::repo
    end

    subgraph BE["Backend modules"]
        direction TB
        bauth["auth"]:::ctrl
        baff["affiliate"]:::ctrl
        buser["user"]:::ctrl
        bprog["progress"]:::ctrl
        bvoc["vocabulary"]:::ctrl
        bnotes["notes"]:::ctrl
        bsch["schreiben"]:::ctrl
        bspr["sprechen"]:::ctrl
        bbill["billing → 404"]:::removed
    end

    fauth -- "7 calls · /auth/*" --> bauth
    faff -- "/affiliate/validate" --> baff
    fuser -- "/users/me, /me/plan, /me/tour-completed" --> buser
    fprog -- "/progress/*" --> bprog
    fvoc -- "/vocabulary/*" --> bvoc
    fnotes -- "/notes/*" --> bnotes
    fsch -- "/schreiben/*" --> bsch
    fspr -- "/sprechen/*" --> bspr
    fbill -- "/billing/checkout" --> bbill

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef bad fill:#d1242f,stroke:#a40e26,color:#fff
    classDef removed fill:#eee,stroke:#c00,color:#c00,stroke-dasharray: 3 3
```

## 3. Module `auth`

```mermaid
flowchart LR
    subgraph FE["repositories/auth.ts · authRepository"]
        direction TB
        signup["signup"]:::repo
        login["login"]:::repo
        logout["logout"]:::repo
        verify["verifyEmail"]:::repo
        resend["resendVerification"]:::repo
        forgot["forgotPassword"]:::repo
        reset["resetPassword"]:::repo
    end

    subgraph BE["src/modules/auth · AuthController"]
        direction TB
        csignup["signup"]:::ctrl
        clogin["login"]:::ctrl
        clogout["logout"]:::ctrl
        cverify["verifyEmail"]:::ctrl
        cresend["resendVerification"]:::ctrl
        cforgot["forgotPassword"]:::ctrl
        creset["resetPassword"]:::ctrl
    end

    signup -- "POST /auth/signup 🌐" --> csignup
    login -- "POST /auth/login 🌐" --> clogin
    logout -- "POST /auth/logout 🌐" --> clogout
    verify -- "GET /auth/verify-email?token= 🌐" --> cverify
    resend -- "POST /auth/resend-verification 🌐" --> cresend
    forgot -- "POST /auth/forgot-password 🌐" --> cforgot
    reset -- "POST /auth/reset-password 🌐" --> creset

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
```

## 4. Module `user`

```mermaid
flowchart LR
    subgraph FE["repositories/user.ts · userRepository"]
        direction TB
        profile["getProfile"]:::repo
        plan["getPlan"]:::repo
        tour["completeTour"]:::repo
    end

    subgraph BE["src/modules/user · UserController"]
        direction TB
        cprofile["getProfile"]:::ctrl
        cplan["getPlan"]:::ctrl
        ctour["completeTour"]:::ctrl
        cupdate["update<br/>PUT /users/me"]:::unused
        cdelete["delete<br/>DELETE /users/me"]:::unused
        csub["subscribe<br/>POST /users/me/subscribe<br/>tests only"]:::unused
    end

    profile -- "GET /users/me 🔒" --> cprofile
    plan -- "GET /users/me/plan 🔒" --> cplan
    tour -- "POST /users/me/tour-completed 🔒" --> ctour

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef bad fill:#d1242f,stroke:#a40e26,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
```

## 5. Module `affiliate`

```mermaid
flowchart LR
    subgraph FE["repositories/affiliate.ts · affiliateRepository"]
        direction TB
        validate["validateReferral"]:::repo
    end

    subgraph AFF["b1-affiliate-app"]
        direction TB
        affapp["influencer + admin screens"]
    end

    subgraph BE["src/modules/affiliate · AffiliateController"]
        direction TB
        cvalidate["validateCode"]:::ctrl
        credeem["redeemPromo<br/>POST /affiliate/promo/redeem<br/>no frontend screen"]:::unused
        cinf["login · dashboard ·<br/>generatePromo · listPromos"]:::ctrl
        cadmin["createInfluencer · listInfluencers ·<br/>updateInfluencer · payout"]:::ctrl
    end

    validate -- "GET /affiliate/validate/:code 🌐" --> cvalidate
    affapp -- "/affiliate/login, /dashboard, /promo/* · influencer JWT" --> cinf
    affapp -- "/affiliate/admin/* · x-admin-secret" --> cadmin

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
```

## 6. Module `progress`

```mermaid
flowchart LR
    subgraph FE["repositories/progress.ts · progressRepository"]
        direction TB
        get["get"]:::repo
        save["save"]:::repo
        getall["getAll<br/>defined, never called"]:::unused
    end

    subgraph BE["src/modules/progress · ProgressController"]
        direction TB
        cget["get"]:::ctrl
        csave["save · upsert"]:::ctrl
        cgetall["getAll"]:::unused
    end

    get -- "GET /progress/:moduleId 🔒" --> cget
    save -- "PUT /progress/:moduleId 🔒" --> csave
    getall -. "GET /progress 🔒" .-> cgetall

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
```

## 7. Module `vocabulary`

```mermaid
flowchart LR
    subgraph FE["repositories/vocabulary.ts · vocabularyRepository"]
        direction TB
        getall["getAll"]:::repo
        add["add"]:::repo
        update["update<br/>defined, never called"]:::unused
        del["delete"]:::repo
    end

    subgraph BE["src/modules/vocabulary · VocabularyController"]
        direction TB
        cget["getByUser"]:::ctrl
        cadd["add"]:::ctrl
        cupdate["update"]:::unused
        cdel["delete"]:::ctrl
    end

    getall -- "GET /vocabulary 🔒" --> cget
    add -- "POST /vocabulary 🔒" --> cadd
    update -. "PUT /vocabulary/:id 🔒" .-> cupdate
    del -- "DELETE /vocabulary/:id 🔒" --> cdel

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
```

## 8. Module `notes`

```mermaid
flowchart LR
    subgraph FE["repositories/notes.ts · notesRepository"]
        direction TB
        getall["getAll"]:::repo
        add["add"]:::repo
        update["update"]:::repo
        del["delete"]:::repo
    end

    subgraph BE["src/modules/notes · NotesController"]
        direction TB
        cget["getByUser"]:::ctrl
        cadd["add<br/><i>max 20 text, 10 tick</i>"]:::ctrl
        cupdate["update<br/><i>HTML allowlist sanitizer</i>"]:::ctrl
        cdel["delete"]:::ctrl
    end

    getall -- "GET /notes 🔒" --> cget
    add -- "POST /notes 🔒" --> cadd
    update -- "PUT /notes/:id 🔒" --> cupdate
    del -- "DELETE /notes/:id 🔒" --> cdel

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
```

## 9. Module `schreiben`

```mermaid
flowchart LR
    subgraph FE["repositories/schreiben.ts · schreibenRepository"]
        direction TB
        save["saveVersion"]:::repo
        get["getVersions"]:::repo
        del["deleteVersion"]:::repo
    end

    subgraph BE["src/modules/schreiben · SchreibenController"]
        direction TB
        csave["saveVersion<br/><i>max 5 per task, 20 to 300 words</i>"]:::ctrl
        cget["getVersions"]:::ctrl
        cdel["deleteVersion"]:::ctrl
    end

    save -- "POST /schreiben 🔒" --> csave
    get -- "GET /schreiben/:moduleId/:aufgabeId 🔒" --> cget
    del -- "DELETE /schreiben/:id 🔒" --> cdel

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
```

## 10. Module `sprechen`

```mermaid
flowchart LR
    subgraph FE["repositories/sprechen.ts"]
        direction TB
        upload["uploadAudioToCloudinary"]:::bad
        save["sprechenRepository.save"]:::repo
        get["sprechenRepository.getRecordings"]:::repo
        del["sprechenRepository.delete"]:::repo
    end

    cloud["Cloudinary<br/>video/upload"]

    subgraph BE["src/modules/sprechen · SprechenController"]
        direction TB
        csave["saveRecording<br/><i>max 5 per part, 300 s</i>"]:::ctrl
        cget["getRecordings"]:::ctrl
        cdel["deleteRecording"]:::ctrl
    end

    upload -- "1 · audio file · unsigned preset" --> cloud
    cloud -. "secure_url, public_id" .-> save
    save -- "2 · POST /sprechen 🔒" --> csave
    get -- "GET /sprechen/:moduleId/:teil 🔒" --> cget
    del -- "DELETE /sprechen/:id 🔒" --> cdel

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef ctrl fill:#1a7f37,stroke:#116329,color:#fff
    classDef bad fill:#d1242f,stroke:#a40e26,color:#fff
```

## 11. Removed: `billing`

```mermaid
flowchart LR
    subgraph FE["repositories/billing.ts"]
        checkout["createCheckout<br/>used by presentation/pages/Pricing.tsx"]:::repo
    end

    subgraph BE["src/app.js"]
        h404["/billing/* handler<br/>404 NOT_FOUND"]:::removed
    end

    checkout -- "POST /billing/checkout 🔒" --> h404

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef removed fill:#eee,stroke:#c00,color:#c00,stroke-dasharray: 3 3
```

## 12. Request flow: `vocabularyRepository.add`

```mermaid
sequenceDiagram
    autonumber
    participant UI as Component
    participant CTX as useVocabulary
    participant REPO as vocabularyRepository
    participant HTTP as api.ts
    participant APP as app.js pipeline
    participant MOD as vocabulary module
    participant DB as MongoDB

    UI->>CTX: addWord(deutsch, arabic)
    CTX->>REPO: add({ deutsch, arabic })
    REPO->>HTTP: api.post("/vocabulary", data)
    HTTP->>APP: POST /vocabulary · Bearer JWT
    APP->>APP: codes · DB · CORS · rate limit · sanitize
    APP->>APP: authenticate → req.user.userId
    APP->>MOD: VocabularyController.add
    MOD->>MOD: Joi addVocabSchema
    MOD->>DB: create({ ...data, userId })
    DB-->>MOD: document
    MOD-->>HTTP: 201 · VocabBackend
    HTTP-->>REPO: { data, status }
    REPO-->>CTX: ApiResponse
    CTX-->>UI: new state
```

## 13. Error path

```mermaid
sequenceDiagram
    autonumber
    participant REPO as Repository
    participant HTTP as api.ts
    participant API as Backend
    participant I18N as i18n

    REPO->>HTTP: request
    HTTP->>API: HTTP call
    alt 4xx / 5xx single error
        API-->>HTTP: { error, code, params }
        HTTP->>I18N: t("apiErrors." + code)
    else 400 validation
        API-->>HTTP: { errors[], codes[] }
        HTTP->>I18N: t("apiErrors." + codes[i])
    else network failure
        HTTP->>I18N: t("apiErrors.NETWORK")
    end
    HTTP-->>REPO: { error, code, status }
```

## 14. Target repository layer (clean architecture)

```mermaid
flowchart LR
    subgraph DONE["Done: src/repositories/ · one per backend module"]
        direction TB
        d1["repositories/auth.ts<br/>/auth/* only"]:::repo
        d2["repositories/user.ts<br/>getProfile · getPlan · completeTour"]:::repo
        d3["repositories/affiliate.ts<br/>validateReferral"]:::repo
        d4["repositories/progress.ts"]:::repo
        d5["repositories/vocabulary.ts"]:::repo
        d6["repositories/notes.ts"]:::repo
        d7["repositories/schreiben.ts"]:::repo
        d8["repositories/sprechen.ts"]:::repo
    end

    subgraph TODO["Still to do"]
        direction TB
        n4["sprechen.ts<br/>backend + Cloudinary"]:::bad
        n5["notes.ts<br/>repository + UI constants"]:::bad
        n6["billing.ts → 404"]:::removed
        n7["token in AuthContext,<br/>GlobalChat, api.ts"]:::bad
        n8["affiliate.ts<br/>redeemPromo missing"]:::unused
    end

    subgraph TARGET["Target"]
        direction TB
        a1["adapters/cloudinaryStorage"]
        a2["adapters/tokenStorage"]
        c1["domain/notes constants"]
        r1["affiliateRepository.redeemPromo<br/>+ redeem screen"]:::repo
    end

    n4 --> a1
    n5 --> c1
    n7 --> a2
    n8 --> r1

    classDef repo fill:#438dd5,stroke:#2e6295,color:#fff
    classDef bad fill:#d1242f,stroke:#a40e26,color:#fff
    classDef unused fill:#fff,stroke:#888,color:#888,stroke-dasharray: 4 4
    classDef removed fill:#eee,stroke:#c00,color:#c00,stroke-dasharray: 3 3
```
