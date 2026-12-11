<!-- Animated Gradient Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:0284C7,100:06B6D4&height=200&section=header&text=LearnX10%20Library&fontSize=46&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Free%20Digital%20Library%20%26%20Gamified%20Learning%20Ecosystem&descAlignY=62&descSize=16" width="100%" />
</p>

<!-- Action Buttons -->
<p align="center">
  <a href="https://learnx10library.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/🚀_Launch_LearnX10_Library-06B6D4?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
  <a href="https://learnx10test.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/⚡_Try_JEE_CBT_Test_Series-6366F1?style=for-the-badge&logo=googleclassroom&logoColor=white" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built_At-Age_14-10B981?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Live_in_Production-0EA5E9?style=flat-square" />
  <img src="https://img.shields.io/badge/Access-100%25_Free_for_Students-F59E0B?style=flat-square" />
  <img src="https://img.shields.io/badge/Auth_%26_DB-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" />
</p>

---

### Live Website Preview *(Click to Open)*

<p align="center">
  <a href="https://learnx10library.vercel.app" target="_blank">
    <img src="https://s0.wp.com/mshots/v1/https%3A%2F%2Flearnx10library.vercel.app?w=1200&h=700" alt="LearnX10 Library Live Homepage Preview" width="90%" style="border-radius: 10px;" />
  </a>
</p>

> 💡 *Click the preview above to visit **[learnx10library.vercel.app](https://learnx10library.vercel.app)** live.*

---

### Our Story & Mission

**LearnX10 Foundation** was built on a simple belief: **every student deserves access to quality study materials, regardless of their financial background.**

Started at the **age of 14** using modern AI-assisted engineering (*vibe coding*) and full-stack web tools, what began as a small effort to help classmates find free notes has grown into a complete, paywall-free educational ecosystem serving students preparing for **Class 10–12 Boards, JEE, and NEET**.

---

### Everything LearnX10 Offers

| Feature | How It Works |
| :--- | :--- |
| **📚 Free Digital Library** | Structured catalog of books, revision notes, reference guides, and PYQs for **Class 10–12, JEE & NEET** — searchable and unlockable using earned XP or a quick verification step. |
| **🎮 Gamified XP Economy** | Full student engagement engine where users earn **XP** through **daily streaks, interactive quizzes, a reward spin wheel, GP verification tasks, and referrals**. |
| **🔐 Secure User Accounts** | Powered by **Supabase Authentication & Database** to securely manage student sign-ups, persistent XP balances, unlocked resources, and daily streak records. |
| **⚡ Seamless CBT Test Ecosystem** | Directly connects to **[LearnX10 Test](https://learnx10test.vercel.app/)** for full-length JEE Main, JEE Advanced, and Class 10–12 CBT mock tests with AI tutor support. |
| **📩 Student Resource Requests** | Built-in resource request workflow allowing students to request missing books or notes directly from the platform. |

---

### System Architecture & Tech Stack

```text
Student Browser (Mobile / Desktop)
        │
        ▼
┌───────────────────────────────────────────┐
│   Frontend UI (Next.js / React / CSS)     │
│  • Digital Library & Live Search          │
│  • XP Dashboard, Spin Wheel & Streaks     │
│  • Resource Request & Showcase Modules    │
└───────────────┬───────────────────────────┘
                │
       ┌────────┴────────┐
       ▼                 ▼
┌──────────────┐  ┌─────────────────────────┐
│   Supabase   │  │  Verification & Utils   │
│ • User Auth  │  │ • GP Links Vault Flow   │
│ • XP & Data  │  │ • EmailJS / Requests    │
│ • Row Rules  │  │ • Vercel Edge Hosting   │
└──────────────┘  └─────────────────────────┘
