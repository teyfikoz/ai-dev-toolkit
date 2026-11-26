
## m3e-canvas
**Repo:** [lnkiai/m3e-canvas](https://github.com/lnkiai/m3e-canvas) | ★1,242
Tarayıcıda Material 3 Expressive UI çiz ve vibe-coding prompt'a dönüştür. OCC/SaaS prototip tasarımı için.

- [tgrep](https://github.com/microsoft/tgrep) — Microsoft — Trigram indeksli grep, büyük codebase'lerde hızlı regex arama (client/server) ⭐1858

---
## open-code-review
**Repo:** [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | ★22,686
Alibaba ölçeğinde battle-tested, AI destekli kod inceleme sistemi. Hibrit mimari: hızlı + kapsamlı analiz. TSA / CI pipeline kod kalite ajanı için.

---
## repomix
**Repo:** [yamadashy/repomix](https://github.com/yamadashy/repomix) | ★28,338
Tüm repo'yu LLM için tek kompakt dosyaya paketler — token maliyeti önemli ölçüde düşürür.

## vibe-coding-prompt-template
**Repo:** [KhazP/vibe-coding-prompt-template](https://github.com/KhazP/vibe-coding-prompt-template) | ★3,074
PRD, teknik tasarım ve MVP üretimi için hazır AI IDE prompt şablonları.

## SaaS-Boilerplate
**Repo:** [ixartz/SaaS-Boilerplate](https://github.com/ixartz/SaaS-Boilerplate) | ★7,412
Hazır ticari SaaS boilerplate — auth, billing/abonelik, roller. Yeni micro-SaaS için Next.js şablon.

## ClawRouter
**Repo:** [BlockRunAI/ClawRouter](https://github.com/BlockRunAI/ClawRouter) | ★6,597
Akıllı LLM router — basit promptları ucuz, karmaşıkları premium modele yönlendirir (%78 tasarruf).

## rtk
**Repo:** [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | ★80,323
Rust CLI proxy — geliştirme komutlarında LLM token tüketimini %60-90 azaltır.

---
## atlas
**Repo:** [pacifio/atlas](https://github.com/pacifio/atlas) | ★4,807
Agent'lar için kaynak kontrolü — çoklu coding agent takibi. OCC agent lifecycle yönetimi için.

## OpenResearch
**Repo:** [alphaXiv/OpenResearch](https://github.com/alphaXiv/OpenResearch) | ★4,364
Coding agent'larını research agent'lara dönüştürür. TSA araştırma pipeline'ı.

## cursor-talk-to-figma-mcp
**Repo:** [grab/cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp) | ★7,022
AI Agent'ı Figma ile konuşturan MCP — tasarım → kod. Synaptiq Studio UI geliştirme.

- [whiteboard](https://github.com/devdotfast/whiteboard) — Gerçek zamanlı işbirlikli dijital whiteboard uygulaması ⭐1536

## Kasım 2026 — Native UI Framework

- [rune](https://github.com/anomalyco/rune) — Rust ile native GPU-rendered cross-platform UI framework (macOS/Win/Linux/web): kendi renderer, text, layout, spring animasyonu. Headless mode (PNG render + element tree dump + scripted input) → agent automation için tasarlandı. ⭐3,700 · **Kullanım:** ScreenMesh/TefoBrowser native UI katmanı; Synaptiq Studio desktop shell; agent-headless test pipeline (Playwright alternatifi desktop app'ler için).


## 13 Kasım 2026 — Safari sekmelerinden eklenenler

- [axe-core](https://github.com/dequelabs/axe-core) — Otomatik web erişilebilirlik (a11y) test motoru. ⭐7815 · **Kullanım:** RoboCheckIn güvenlik taramasına a11y raporu; KredimPlus/B2BLife WCAG kontrolü

---
## rivvian "Full Web Studio" Stacks (Nov 2026 — 900K+ stars)

Aşağıdaki 15 repo Claude Fable 5.2 / Opus 5.5 ile "fikir → uygulama" akışı için valide edildi.

### Runtime & Build
- [bun](https://github.com/oven-sh/bun) ★78K — Node alternatifi, test+bundle+çalıştır tek araç; Groq servislerimizde Node yerine dene
- [vite](https://github.com/vitejs/vite) ★73K — Anlık HMR build aracı (zaten KredimPlus/TSA'da kullanıyoruz)
- [biome](https://github.com/biomejs/biome) ★18K — ESLint+Prettier yerine tek geçiş format+lint; CI hızlandırır

### UI Frameworks
- [svelte](https://github.com/sveltejs/svelte) ★82K — Derleme zamanı reaktivite, sıfır runtime; lightweight SaaS için ideal
- [solid](https://github.com/solidjs/solid) ★33K — Signal tabanlı reaktif UI, React'ten hızlı
- [vue](https://github.com/vuejs/core) ★49K — Aşamalı framework; KredimPlus migrasyonu için aday

### Content & Static
- [astro](https://github.com/withastro/astro) ★49K — İçerik siteleri için SSG/SSR; How2TakeOff landing için değerlendir

### State & Data
- [zustand](https://github.com/pmndrs/zustand) ★52K — Redux'tan hafif state yönetimi; TSA frontend'e ekle
- [tanstack-query](https://github.com/TanStack/query) ★44K — Server state, cache, refetch; B2BLife dashboard için
- [zod](https://github.com/colinhacks/zod) ★37K — TypeScript şema doğrulama (zaten bazı servislerde var)
- [trpc](https://github.com/trpc/trpc) ★35K — End-to-end type-safe API; NativeScript StockPulse için

### Backend & Server
- [hono](https://github.com/honojs/hono) ★23K — Minimaçist web sunucu, her yerde çalışır; microservice sarmalayıcı
- [appwrite](https://github.com/appwrite/appwrite) ★47K — Self-host auth+DB+storage (Hetzner'da çalışır, Supabase yasak → bu alternatif)

### Mobile
- [expo](https://github.com/expo/expo) ★38K — LayoverKit/StockPulse için iOS+Android tek codebase (zaten kullanıyoruz)
- [tauri](https://github.com/tauri-apps/tauri) ★89K — Web tech ile güvenli masaüstü uygulama; GlobalKariyerim desktop versiyonu için

