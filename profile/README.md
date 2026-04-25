<!--
  Creatin — Org Profile README
  Rendered at https://github.com/Creatin-Creator-App
-->

<div align="center">

<a href="https://creatin.ca">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:E07A5F,100:3B82F6&height=240&section=header&text=Creatin&fontSize=88&fontAlignY=38&fontColor=ffffff&desc=Where%20creators%20and%20brands%20build%20together&descAlign=50&descAlignY=62&descSize=18&animation=fadeIn" alt="Creatin" width="100%" />
</a>

<br />

<a href="https://creatin.ca">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=E07A5F&center=true&vCenter=true&width=720&lines=Swipe.+Pitch.+Partner.+Get+paid.;A+two-sided+marketplace+for+the+creator+economy.;Funded+campaigns+%E2%80%A2+Verified+partnerships+%E2%80%A2+Stripe+Connect+payouts." alt="tagline" />
</a>

<br /><br />

<a href="https://creatin.ca"><img src="https://img.shields.io/badge/Live-creatin.ca-E07A5F?style=for-the-badge&logo=vercel&logoColor=white" alt="Live site"></a>
<img src="https://img.shields.io/badge/Status-Production-3B82F6?style=for-the-badge" alt="Status">
<img src="https://img.shields.io/badge/Built_with-Supabase_%2B_React_%2B_Expo-1a1a1a?style=for-the-badge&logo=supabase&logoColor=3FCF8E" alt="Stack">
<img src="https://img.shields.io/badge/Made_in-Canada%20%F0%9F%8D%81-E07A5F?style=for-the-badge" alt="Made in Canada">

</div>

<br />

<div align="center">
  <table>
    <tr>
      <td align="center" width="33%">
        <h3>Discover</h3>
        <sub>Creators swipe through funded campaigns matched to their niche.</sub>
      </td>
      <td align="center" width="33%">
        <h3>Negotiate</h3>
        <sub>Per-campaign threads with sanitized, rate-limited messaging.</sub>
      </td>
      <td align="center" width="33%">
        <h3>Get paid</h3>
        <sub>Escrowed budgets release to creators via Stripe Connect.</sub>
      </td>
    </tr>
  </table>
</div>

---

## What Creatin is

**Creatin** is a two-sided marketplace where creators and brands run influencer campaigns end-to-end — from discovery to payout — without leaving the app. Brands fund a campaign budget up front; creators see only campaigns they qualify for; deals close in-thread; money moves through Stripe Connect with a transparent fee.

> Creators don't chase invoices. Brands don't wire money into the dark. Everyone sees the same source of truth.

<br />

<table>
<tr>
<td width="50%" valign="top">

### For creators

- **Swipeable discovery deck** — campaigns matched to your platforms, niche, and follower band
- **Multi-platform identity** — link Instagram, TikTok, and YouTube; we pull live insights and engagement
- **Bid in seconds** — flat-rate, CPM, or hybrid proposals with one tap
- **In-thread negotiation** — messaging is per-campaign, not per-brand, so context never leaks
- **Stripe Connect payouts** — onboard once, get paid directly from each accepted deal
- **Verified-partnership reviews** — your track record is portable and provable

</td>
<td width="50%" valign="top">

### For brands

- **Funded campaigns only** — budget is escrowed before a campaign goes live
- **Targeted reach** — filter by category, follower range, platform, location
- **Atomic bid acceptance** — accepting a bid reserves budget in the same transaction
- **Manage workspace** — kanban-style partnerships board with status, spend, and message threads
- **Payout caps** — flat / CPM / hybrid with per-bid and per-campaign ceilings
- **Team invites + admin approval** — brand accounts pass an admin review before going live

</td>
</tr>
</table>

---

## The two surfaces

<table>
<tr>
<td width="50%" valign="top">

### <picture><img src="https://img.shields.io/badge/-Web-000?style=flat-square&logo=vercel&logoColor=white" /></picture> &nbsp; [`creatin-web`](https://github.com/Creatin-Creator-App/creatin-web)

**The full marketplace.** Where brands run campaigns, admins moderate the platform, and creators do deep work — analytics, payouts, contracts.

<sub>**Live:** [creatin.ca](https://creatin.ca) · **Staging:** [staging.creatin.ca](https://staging.creatin.ca)</sub>

```
React 19  ·  Vite  ·  Tailwind 4  ·  TanStack Query
React Hook Form  ·  Zod  ·  Headless UI  ·  Recharts
Vitest  ·  Playwright  ·  MSW
Vercel auto-deploy from main
```

**Surfaces it owns**
- Brand campaign builder + funding flow
- Admin platform snapshot + daily metrics
- Stripe Connect onboarding + payout dashboard
- Cross-platform creator analytics
- Brand approval + moderation tooling

</td>
<td width="50%" valign="top">

### <picture><img src="https://img.shields.io/badge/-Mobile-000?style=flat-square&logo=expo&logoColor=white" /></picture> &nbsp; [`creatin`](https://github.com/Creatin-Creator-App/creatin) (mobile)

**The creator-first surface.** Built for the swipe — discovery, bids, and replies in your pocket. Brands can triage on the go, but the heavy lifting still lives on web.

<sub>**Distribution:** Expo / EAS to iOS + Android</sub>

```
React Native 0.81  ·  Expo 54  ·  Expo Router
React Navigation  ·  React Native Paper
Shares the Supabase backend with web (consumer-only)
```

**Surfaces it owns**
- Swipeable campaign deck (the original Creatin moment)
- Push-notified bid + message activity
- Mobile OAuth flows for Instagram / TikTok / YouTube
- On-the-go brand triage of inbound bids

</td>
</tr>
</table>

---

## Architecture at a glance

```mermaid
flowchart LR
    subgraph Clients["Clients"]
        W["creatin-web<br/>React 19 · Vite"]
        M["creatin (mobile)<br/>Expo · React Native"]
    end

    subgraph Edge["Supabase Edge — Deno Functions"]
        VAL["validate-message<br/>XSS + rate limit"]
        STRIPE["stripe-* <br/>connect · webhook · portal"]
        OAUTH["*-oauth-*<br/>Instagram · TikTok · YouTube"]
        INSIGHTS["fetch-*-insights<br/>platform analytics"]
    end

    subgraph DB["Supabase Postgres — RLS-enforced"]
        USERS["users · user_profiles<br/>creator_profiles · brand_accounts"]
        SOCIAL["social_accounts<br/>per-platform tokens"]
        CAMP["campaigns · campaign_briefs<br/>bids · decisions"]
        MSG["brand_creator_conversations<br/>brand_creator_messages"]
        PAY["escrow · payouts<br/>brand_reviews"]
    end

    subgraph Outside["External"]
        IG["Instagram"]
        TT["TikTok"]
        YT["YouTube"]
        SC["Stripe Connect"]
        CL["Cloudinary"]
        SE["Sentry"]
    end

    W -->|JWT| Edge
    M -->|JWT| Edge
    W -->|RLS queries| DB
    M -->|RLS queries| DB

    VAL --> MSG
    STRIPE <--> SC
    STRIPE --> PAY
    OAUTH <--> IG & TT & YT
    OAUTH --> SOCIAL
    INSIGHTS --> SOCIAL

    W -.->|images| CL
    M -.->|images| CL
    W -.->|errors| SE
    M -.->|errors| SE

    classDef client fill:#8B5CF6,stroke:#6D28D9,color:#fff
    classDef edge fill:#DB2777,stroke:#9D174D,color:#fff
    classDef db fill:#0F766E,stroke:#134E4A,color:#fff
    classDef ext fill:#1F2937,stroke:#111827,color:#fff
    class W,M client
    class VAL,STRIPE,OAUTH,INSIGHTS edge
    class USERS,SOCIAL,CAMP,MSG,PAY db
    class IG,TT,YT,SC,CL,SE ext
```

<sub>One Postgres. One auth boundary. Two clients. Edge functions handle anything that needs a secret or a third-party round-trip.</sub>

---

## The stack, in detail

<div align="center">

**Frontend**

<img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
<img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" />
<img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" />
<img src="https://img.shields.io/badge/Headless_UI-66E3FF?style=for-the-badge&logo=headlessui&logoColor=black" />
<img src="https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge" />

**Mobile**

<img src="https://img.shields.io/badge/React_Native_0.81-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/Expo_54-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/Expo_Router-000020?style=for-the-badge&logo=expo&logoColor=white" />
<img src="https://img.shields.io/badge/React_Native_Paper-6200EE?style=for-the-badge" />

**Backend & data**

<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Deno_Edge-000000?style=for-the-badge&logo=deno&logoColor=white" />
<img src="https://img.shields.io/badge/Row_Level_Security-0F766E?style=for-the-badge&logo=postgresql&logoColor=white" />

**Money, media, identity**

<img src="https://img.shields.io/badge/Stripe_Connect-635BFF?style=for-the-badge&logo=stripe&logoColor=white" />
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" />
<img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" />
<img src="https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white" />
<img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
<img src="https://img.shields.io/badge/Apple-000000?style=for-the-badge&logo=apple&logoColor=white" />

**Quality, ops, observability**

<img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" />
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
<img src="https://img.shields.io/badge/MSW-FF6A33?style=for-the-badge&logo=mockserviceworker&logoColor=white" />
<img src="https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />

</div>

---

## Repositories

<table>
<thead>
<tr><th align="left">Repo</th><th align="left">What it is</th><th align="left">Status</th></tr>
</thead>
<tbody>
<tr>
  <td><a href="https://github.com/Creatin-Creator-App/creatin-web"><b>creatin-web</b></a></td>
  <td>The web platform + landing page. React 19 / Vite, deploys to <a href="https://creatin.ca">creatin.ca</a> via Vercel.</td>
  <td><img src="https://img.shields.io/badge/private-181717?style=flat&logo=github&logoColor=white" /> &nbsp; <img src="https://img.shields.io/badge/prod-live-22c55e?style=flat" /></td>
</tr>
<tr>
  <td><a href="https://github.com/Creatin-Creator-App/creatin"><b>creatin</b></a></td>
  <td>The creator + brand mobile app. React Native 0.81 / Expo 54, ships via EAS to iOS &amp; Android.</td>
  <td><img src="https://img.shields.io/badge/private-181717?style=flat&logo=github&logoColor=white" /> &nbsp; <img src="https://img.shields.io/badge/Expo-EAS-000020?style=flat&logo=expo&logoColor=white" /></td>
</tr>
<tr>
  <td><a href="https://github.com/Creatin-Creator-App/.github"><b>.github</b></a></td>
  <td>This profile and shared org workflows.</td>
  <td><img src="https://img.shields.io/badge/public-22c55e?style=flat&logo=github&logoColor=white" /></td>
</tr>
</tbody>
</table>

---

## How a deal flows

```mermaid
sequenceDiagram
    autonumber
    participant B as Brand
    participant W as creatin-web
    participant DB as Supabase
    participant S as Stripe Connect
    participant M as creatin (mobile)
    participant C as Creator

    B->>W: Build campaign + fund budget
    W->>S: Reserve escrow
    S-->>DB: campaign.funded = true
    DB-->>M: Campaign appears in Discover deck
    C->>M: Swipe right · submit bid
    M->>DB: insert bid
    DB-->>W: Bid hits brand inbox
    B->>W: Accept bid (atomic budget reservation)
    W->>DB: decisions.accepted + reserve funds
    C-->>B: In-thread negotiation (per-campaign)
    Note over B,C: Work happens off-platform — content delivered
    B->>W: Mark partnership complete
    W->>S: Transfer payout to creator (minus 4% fee)
    S-->>C: Money lands in connected account
    C->>W: Leave brand review (verified partnership)
```

---

## Principles we build by

<table>
<tr>
  <td valign="top" width="33%">
    <h4>One source of truth</h4>
    <sub>One Postgres, RLS-enforced. Web and mobile read the same rows. No drift, no shadow tables, no "mobile cache that's actually authoritative."</sub>
  </td>
  <td valign="top" width="33%">
    <h4>Money is not optional</h4>
    <sub>Campaigns can't go live without a funded budget. Bids reserve money atomically. Payouts go through Stripe Connect — never a wire, never a screenshot.</sub>
  </td>
  <td valign="top" width="33%">
    <h4>Trust is provable</h4>
    <sub>Every accepted partnership becomes a verifiable review on a creator's profile. Brand accounts pass admin approval. Identity is linked, not claimed.</sub>
  </td>
</tr>
<tr>
  <td valign="top" width="33%">
    <h4>Type-safe at the boundary</h4>
    <sub>Zod schemas in <code>src/lib/types.ts</code> are the real type contract. Database, edge functions, and client all converge on the same shapes.</sub>
  </td>
  <td valign="top" width="33%">
    <h4>Edge for secrets, RLS for reads</h4>
    <sub>If it touches a third-party token or a webhook, it lives in a Deno edge function. If it touches user data, RLS decides — not the client.</sub>
  </td>
  <td valign="top" width="33%">
    <h4>Mobile is a consumer</h4>
    <sub>Schema lives with the web repo. Mobile never authors a migration. The DB-sync swarm keeps both surfaces honest on every change.</sub>
  </td>
</tr>
</table>

---

## By the numbers

<div align="center">

<table>
  <tr>
    <td align="center" width="20%">
      <h2>3</h2>
      <sub><b>Social platforms</b><br/>Instagram · TikTok · YouTube</sub>
    </td>
    <td align="center" width="20%">
      <h2>72+</h2>
      <sub><b>Edge functions</b><br/>Deno on Supabase</sub>
    </td>
    <td align="center" width="20%">
      <h2>236</h2>
      <sub><b>SQL migrations</b><br/>RLS-enforced schema</sub>
    </td>
    <td align="center" width="20%">
      <h2>2</h2>
      <sub><b>Native surfaces</b><br/>Web + iOS/Android</sub>
    </td>
    <td align="center" width="20%">
      <h2>4%</h2>
      <sub><b>Creator fee</b><br/>Brands pay 0% platform fee</sub>
    </td>
  </tr>
</table>

<br />

<img src="https://img.shields.io/github/followers/Creatin-Creator-App?style=for-the-badge&logo=github&logoColor=white&label=Followers&labelColor=1a1a1a&color=E07A5F" alt="Followers" />
&nbsp;
<a href="https://github.com/Creatin-Creator-App"><img src="https://img.shields.io/badge/Org-Creatin--Creator--App-3B82F6?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a1a" alt="Org" /></a>
&nbsp;
<a href="https://creatin.ca"><img src="https://img.shields.io/website?url=https%3A%2F%2Fcreatin.ca&style=for-the-badge&label=creatin.ca&labelColor=1a1a1a&up_color=3B82F6&up_message=online" alt="Site status" /></a>

<br /><br />

<sub>Most repos are private — public stats only reflect the open surface. The numbers above are the substantive ones.</sub>

</div>

---

## Founded by

<div align="center">
<sub>Three co-founders, one product. Built from Canada, shipping to creators and brands worldwide.</sub>
</div>

<br />

<table align="center">
  <tr>
    <td align="center" width="33%" valign="top">
      <a href="https://www.instagram.com/brianwallack/">
        <img src="https://raw.githubusercontent.com/Creatin-Creator-App/.github/main/profile/assets/founders/brian.png" width="140" height="140" alt="Brian Wallack" />
      </a>
      <h3>Brian Wallack</h3>
      <sub><b>Co-founder &middot; Chief Executive Officer</b></sub>
      <br /><br />
      <a href="https://www.linkedin.com/in/brian-wallack-a83562303/">
        <img src="https://img.shields.io/badge/LinkedIn-brian--wallack-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1a1a" alt="Brian on LinkedIn" />
      </a>
      <br />
      <a href="https://www.instagram.com/brianwallack/">
        <img src="https://img.shields.io/badge/Instagram-%40brianwallack-E07A5F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1a1a" alt="Brian on Instagram" />
      </a>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.instagram.com/thelucasdevexperiment/">
        <img src="https://raw.githubusercontent.com/Creatin-Creator-App/.github/main/profile/assets/founders/lucas.png" width="140" height="140" alt="Lucas Krawczak" />
      </a>
      <h3>Lucas Krawczak</h3>
      <sub><b>Co-founder &middot; Chief Technology Officer</b></sub>
      <br /><br />
      <a href="https://www.linkedin.com/in/lucaskrawczak/">
        <img src="https://img.shields.io/badge/LinkedIn-lucaskrawczak-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1a1a" alt="Lucas on LinkedIn" />
      </a>
      <br />
      <a href="https://www.instagram.com/thelucasdevexperiment/">
        <img src="https://img.shields.io/badge/Instagram-%40thelucasdevexperiment-E07A5F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1a1a" alt="Lucas on Instagram" />
      </a>
    </td>
    <td align="center" width="33%" valign="top">
      <a href="https://www.instagram.com/jaden.versluis/">
        <img src="https://raw.githubusercontent.com/Creatin-Creator-App/.github/main/profile/assets/founders/jaden.png" width="140" height="140" alt="Jaden Versluis" />
      </a>
      <h3>Jaden Versluis</h3>
      <sub><b>Co-founder &middot; Chief Operating &amp; Marketing Officer</b></sub>
      <br /><br />
      <a href="https://www.linkedin.com/in/jaden-versluis-00875a211/">
        <img src="https://img.shields.io/badge/LinkedIn-jaden--versluis-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1a1a" alt="Jaden on LinkedIn" />
      </a>
      <br />
      <a href="https://www.instagram.com/jaden.versluis/">
        <img src="https://img.shields.io/badge/Instagram-%40jaden.versluis-E07A5F?style=for-the-badge&logo=instagram&logoColor=white&labelColor=1a1a1a" alt="Jaden on Instagram" />
      </a>
    </td>
  </tr>
</table>

---

## Get in

<div align="center">

<a href="https://creatin.ca">
  <img src="https://img.shields.io/badge/%E2%86%92%20Try%20Creatin-creatin.ca-E07A5F?style=for-the-badge&labelColor=1a1a1a" alt="Try Creatin" />
</a>
&nbsp;
<a href="mailto:hello@creatin.ca">
  <img src="https://img.shields.io/badge/%E2%9C%89%20Partnerships-hello%40creatin.ca-3B82F6?style=for-the-badge&labelColor=1a1a1a" alt="Email" />
</a>
&nbsp;
<a href="https://github.com/Creatin-Creator-App">
  <img src="https://img.shields.io/badge/%E2%98%85%20Follow%20on-GitHub-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1a1a" alt="Follow" />
</a>

</div>

<br />

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:E07A5F&height=120&section=footer" width="100%" alt="" />

<sub>Built in Canada &nbsp;·&nbsp; <code>creatin.ca</code> &nbsp;·&nbsp; © Creatin</sub>

</div>
