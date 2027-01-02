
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


## 7 Aralık 2026 — Geliştirici Araçlar

| Repo | Not |
|------|-----|
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | El yazısı tanıma ve dönüşüm. **Kullanım:** Sketch → kod otomasyonu |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | AI slop tespiti ve kalite kontrolü. **Kullanım:** Üretilen içerik kalite gate |


## 8 Aralık 2026 — Gömülü Sistemler & Mikrodenetleyici Geliştirme (Arduino / ESP32 / MicroPython)

- [arduino/arduino-ide](https://github.com/arduino/arduino-ide) — Arduino IDE 2.x — Eclipse Theia tabanlı modern gömülü sistem IDE'si; otomatik tamamlama, canlı hata ayıklama (debugger) ve seri çizici içerir. (Lisans: `AGPL-3.0`) ⭐3414 · **Kullanım:** Gömülü sistem prototipleme ve donanım içerikleri; AGPL-3.0 lisansı nedeniyle ticari SaaS içine gömülmez, geliştirme aracı olarak kullanılır.
- [jrowberg/i2cdevlib](https://github.com/jrowberg/i2cdevlib) — AVR, Arduino ve C++ tabanlı mikrodenetleyiciler için MPU6050 IMU başta olmak üzere geniş kapsamlı I2C sensör sürücü kütüphanesi koleksiyonu. (Lisans: `NOASSERTION`) ⭐4291 · **Kullanım:** IMU/sensör okuma ve robotik denge prototipleri için endüstri klasiği sürücü arşivi (son commit Ağu 2025, olgun referans).
- [micropython/micropython](https://github.com/micropython/micropython) — Mikrodenetleyiciler (ESP32, RP2040, STM32) ve kısıtlı gömülü sistemler için yalın ve yüksek verimli Python 3 uygulaması. (Lisans: `NOASSERTION`) ⭐22282 · **Kullanım:** Python ile hızlı IoT, sensör okuma ve uç (edge) otomasyon prototipleme; C yazmadan donanım kontrolü.
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) — Espressif ESP32 SoC ailesi (Wi-Fi, BLE, ESP32-S3 kamera/AI) için resmi Arduino çekirdeği ve donanım soyutlama kütüphanesi. (Lisans: `LGPL-2.1`) ⭐17896 · **Kullanım:** Kablosuz IoT düğümleri, lokal kamera/ses uç cihazları ve akıllı donanım prototipleri (LGPL-2.1).

## 17 Aralık 2026 — AeroTrain/TMS + motion + audit taraması

- [dequelabs/axe-core-npm](https://github.com/dequelabs/axe-core-npm) — `@axe-core/playwright`: WebKit sayfasında WCAG 2 A/AA taraması — **REF (ana araç)**. ⭐744 · MPL-2.0
- [sitespeedio/browsertime](https://github.com/sitespeedio/browsertime) — macOS Safari (safaridriver) ile performans metrikleri — **REF**. ⭐653 · Apache-2.0
- [sitespeedio/sitespeed.io](https://github.com/sitespeedio/sitespeed.io) — `-b safari` ile kapsamlı perf raporu (Lighthouse eklentisi kapalı) — **REF**. ⭐5.060 · MIT
- [GoogleChrome/web-vitals](https://github.com/GoogleChrome/web-vitals) — Safari'de FCP/LCP/INP/TTFB çalışır, CLS yalnızca Chromium — **REF (kısmi)**. ⭐8.725 · Apache-2.0
- [lycheeverse/lychee](https://github.com/lycheeverse/lychee) — tarayıcısız kırık link tarayıcı — **REF**. ⭐4.214 · Apache-2.0
- [html-validate/html-validate](https://github.com/html-validate/html-validate) — build çıktısı HTML/a11y lint — **REF**. ⭐20 (GitLab aynası) · MIT
- GoogleChrome/lighthouse ⭐31.389, harlan-zw/unlighthouse ⭐5.004, pa11y/pa11y ⭐4.615, IBMa/equal-access ⭐790 — **ATLA** (Chrome/Chromium zorunlu → yasak)

## 25 Aralık 2026: Antigravity araştırmasından gelen liste

Yıldız ve lisans GitHub’dan okundu; KUR yazmayanlar kurulmadı ve kodu denetlenmedi.

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Not |
|---|---|---|---|---|---|
| [knowsuchagency/mcp2cli](https://github.com/knowsuchagency/mcp2cli) | MCP, OpenAPI ve GraphQL sunucularını komut satırına çevirme | **REF** | 2,471 | MIT | CorpBridge’deki isteğe bağlı araç keşfi için yöntem kaynağı |

## 1 Ocak 2027: kendi Python kütüphanelerimiz

MIT, 0.1.0, Python 3.10–3.14. Hepsi MCP sunucusu olarak da çalışır.

- [darkpatternhunter](https://github.com/teyfikoz/darkpatternhunter): HTML içinde 12 tür aldatıcı tasarımı bulur. **KULLAN:** kendi ödeme ve çerez sayfalarımızı denetlemek için.
- [datasynesthesia](https://github.com/teyfikoz/datasynesthesia): sayı dizisini sese çevirir, aykırı değeri duyurur. **KULLAN:** veri videoları.
- [stylometryghost](https://github.com/teyfikoz/stylometryghost): iki metnin yazı biçimini karşılaştırır. Kanıt sayılmaz.
- [bitrotoracle](https://github.com/teyfikoz/bitrotoracle): eskiyen Python kodunu sıralar, kaldırılmış API'leri bulur. **KULLAN:** sürüm yükseltme öncesi tarama.
- [memeticvirus](https://github.com/teyfikoz/memeticvirus): başlıkları kelime kurallarıyla puanlar. İzlenme tahmini değildir.
- [bluffradar](https://github.com/teyfikoz/bluffradar): kurumsal dilde kaçamak ifadeyi bulur. **KULLAN:** kendi satış metinlerimiz.
- [biofocusmcp](https://github.com/teyfikoz/biofocusmcp): uyku ve mesai bilgisine göre yayın uyarısı verir. Tıbbi tavsiye değildir.

## Kendi kütüphanelerimiz: prompt ve skill araçları (2 Ocak 2027)

MIT, 1.0.0, Python 3.10–3.14. Hepsi yerelde çalışır, model çağırmaz ve MCP sunucusu olarak da açılır.

- [promptlintci](https://github.com/teyfikoz/promptlintci): prompt dosyalarını sabit kurallarla denetler, SARIF çıktısı verir. **KULLAN:** prompt içeren depoların CI adımı.
- [prompttranspiler](https://github.com/teyfikoz/prompttranspiler): bir prompt'u Claude, GPT, Gemini, akıl yürüten ve açık ağırlıklı modellerin düzenine çevirir.
- [skillbridge](https://github.com/teyfikoz/skillbridge): skill dosyalarını beş ajan biçimi arasında çevirir ve güvenlik için tarar. **KULLAN:** dışarıdan skill kurmadan önce ilk tarama.
- [skillrouter](https://github.com/teyfikoz/skillrouter): sorguya göre skill sıralar, çakışan ve hiç eşleşmeyen skill'leri bulur.

## Beceri taraması: 2 Ocak 2027

- [tiran/agent-skills](https://github.com/tiran/agent-skills): Güvenli Python yayın hattı; `secure-python-release-pipeline` kuruldu. **KUR** · ⭐6 · Apache-2.0
- [Paldom/python-skills](https://github.com/Paldom/python-skills): Python paket becerileri; kendi test becerimiz kapsıyor. **REF** · ⭐6 · MIT
- [astral-sh/agent-plugins](https://github.com/astral-sh/agent-plugins): uv, ruff ve ty eklentileri; ihtiyaç olursa kurulur. **REF** · ⭐331 · Apache-2.0
- [Naareman/python-package-development](https://github.com/Naareman/python-package-development): Küçük ve kapsamı elimizde olan bir beceri. **ATLA** · ⭐2 · MIT
