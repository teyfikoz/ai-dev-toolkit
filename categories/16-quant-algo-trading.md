# Quant & Algo Trading

## Claude Trading Skills (13 Kas 2026 — Astra audit referansları)

- [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) — 60+ Claude Code trading skill'i: market-regime (breadth, FTD, distribution day), trade-planning (**Drawdown Circuit Breaker**, **Pre-Trade Discipline Gate**, Position Sizer), trade-memory (**Trader Memory Core**, Signal Postmortem, **Weekly Performance Digest**, Trade Performance Coach), strategy-research (Backtest Expert, **Edge Strategy Reviewer** — overfitting/sample-size kritiği, Residual Edge Analyzer). Workflow'lar YAML manifest; hepsi insan onay kapılı, otomatik emir yok. **Kullanım:** Astra `astra_daily_digest.py` (Weekly Performance Digest), replay kritiği (Edge Strategy Reviewer), konsey prompt tasarımı.
- [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) — 11 skill'lik sıralı day-trading iş akışı: Scanner → News → Entry Timer → Exit Planner (stop+hedef girişten önce) → Time Machine (10K senaryo + tarihsel replay: "target first %29 / stop first %26 / open %45") → Budget → Risk → Broker → Alerts. Kural: "No trade goes through until you say yes"; pozisyon = max kayıp ÷ stop mesafesi. **Kullanım:** Astra giriş öncesi R-bazlı boyutlama ve Time Machine tarzı senaryo tablosu (gölge masası çıkış kanıtı).

| # | Repo | Stars | Ne İşe Yarar? | GitHub |
|---|------|-------|--------------|--------|
| 1 | **freqtrade** | 50,000 | Kripto trading botu — 300+ strateji, Telegram botu, backtesting, web UI, Docker. OKX/Binance/Bybit entegrasyonu. | [link](https://github.com/freqtrade/freqtrade) |
| 2 | **CCXT** | 34,000 | 100+ kripto borsa için tek Python/JS/PHP kütüphanesi — OKX, Binance, Coinbase, Kraken. REST + WebSocket. | [link](https://github.com/ccxt/ccxt) |
| 3 | **Zipline** | 20,000 | Pythonic algoritmik trading backtesting kütüphanesi — event-driven, Pandas uyumlu. Quantopian mirasçısı. | [link](https://github.com/quantopian/zipline) |
| 4 | **Lean (QuantConnect)** | 19,000 | C# ve Python ile algoritmik trading motoru — 200+ varlık sınıfı, live trading, QuantConnect bulut entegrasyonu. | [link](https://github.com/QuantConnect/Lean) |
| 5 | **Hummingbot** | 19,000 | Açık kaynak yüksek frekanslı kripto market making botu — 40+ borsa, AMM/CEX desteği. | [link](https://github.com/hummingbot/hummingbot) |
| 6 | **TradingAgents** | 2,000 | Çok-agent LLM finansal trading framework — fundamental, sentiment, teknik analist + trader ve risk agent rolleri. | [link](https://github.com/TauricResearch/TradingAgents) |
| 7 | **FinRL-Trading** | 3,000 | LLM çağı için üretim hazır AI trading altyapısı — modüler mimari, backtesting, live execution. | [link](https://github.com/AI4Finance-Foundation/FinRL-Trading) |
| 8 | **awesome-quant** | 4,000 | Quant finans için en kapsamlı kaynak listesi — Python, R, Matlab, Julia, C++ kütüphaneleri. | [link](https://github.com/wilsonfreitas/awesome-quant) |

## suislanchez/polymarket-kalshi-weather-bot
Polymarket/Kalshi hava durumu tahmin piyasası botu. GFS ensemble, Kelly kriteri, React dashboard. Kar: $1.8K+
- **Stars:** 620 | **Language:** Python
- **Tags:** prediction-markets, kalshi, polymarket, ensemble-forecasting, kelly-criterion
- **GitHub:** https://github.com/suislanchez/polymarket-kalshi-weather-bot
- **Kullanım:** TechSyncAnalytica DecisionSense için prediction market veri entegrasyonu

## HKUDS/AI-Trader
%100 tam otomatik ajan tabanlı trading sistemi. Piyasa analizi, strateji oluşturma ve emir yürütmeyi uçtan uca AI ajanlarıyla gerçekleştirir.
- **Stars:** 21,650 | **Language:** Python
- **Tags:** ai-trading, autonomous-agents, algo-trading, fully-automated
- **GitHub:** https://github.com/HKUDS/AI-Trader
- **Kullanım:** StockPulse — otonom trading ajan mimarisi referansı. FundPilot için algo-trading motoru entegrasyonu.

### QuantMind (qusong0627)
- **Repo:** https://github.com/qusong0627/QuantMind
- **Stars:** 1,222
- **Açıklama:** AI tabanlı çoklu piyasa kuantitatif ticaret platformu — Microsoft Qlib + RD-Agent faktör evrimi + TradingAgents çoklu ajan entegrasyonu. StockPulse için kuantitatif strateji motoru referansı.

### ai-hedge-fund (virattt)
- **Repo:** https://github.com/virattt/ai-hedge-fund
- **Stars:** 63,187
- **Açıklama:** AI hedge fon ekibi — çoklu ajan tabanlı hisse analiz ve portföy yönetimi. Temel analiz, teknik analiz, sentiment ve risk ajanları. StockPulse + TSA FundPilot için referans mimari.

---
## fly-high
**Repo:** [immortalhowwl/fly-high](https://github.com/immortalhowwl/fly-high) | ★2
Robinhood Chain memecoin trader izleme — 3 fly agent: Follow Trader / Follow Group / Watch Exits + Evolution Lab genetik algoritma simülasyonu. *[Aksiyon: GPT-6 Astra]*

## strategies
**Repo:** [fmzquant/strategies](https://github.com/fmzquant/strategies) | ★5,768
5800+ halka açık trading stratejisi — JS/Python/C++/PineScript/Blockly, tam aranabilir. Backtest referans kütüphanesi. *[Aksiyon: GPT-6 Astra]*

## quant-finance-education
- [gs-quant](https://github.com/goldmansachs/gs-quant) — Goldman Sachs kantitatif finans Python toolkit'i ⭐12,965
- [Financial-Models-Numerical-Methods](https://github.com/cantaro86/Financial-Models-Numerical-Methods) — Olasılık, stokastik süreçler, sayısal yöntemler notebook koleksiyonu ⭐7,454
- [tf-quant-finance](https://github.com/google/tf-quant-finance) — Google'ın TensorFlow tabanlı kantitatif finans kütüphanesi ⭐5,502
- [Finance](https://github.com/shashankvemuri/Finance) — Hisse analizi, teknik göstergeler, portföy optimizasyonu araçları ⭐4,266
- [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) — Modern finans terminali: piyasa analitik, yatırım araştırma ⭐31,675
- [rqalpha](https://github.com/ricequant/rqalpha) — Genişletilebilir algoritmik backtest ve trading framework ⭐6,769
- [Quantitative-Notebooks](https://github.com/LongOnly/Quantitative-Notebooks) — Kantitatif finans ve algoritmik trading eğitim notebookları ⭐1,395
- [optlib](https://github.com/dbrojas/optlib) — Python opsiyon fiyatlama kütüphanesi ⭐1,634
- [optopsy](https://github.com/goldspanlabs/optopsy) — Opsiyon araştırma ve backtesting kütüphanesi ⭐1,476
- [TradeMaster](https://github.com/TradeMaster-NTU/TradeMaster) — RL destekli kantitatif trading platformu ⭐3,073
- [investing-algorithm-framework](https://github.com/coding-kitties/investing-algorithm-framework) — Otomatik trading algoritması geliştirme framework'ü ⭐2,070
- [quant-notes](https://github.com/dingran/quant-notes) — Kantitatif mülakat hazırlık rehberi ⭐975
- [Python_Option_Pricing](https://github.com/dedwards25/Python_Option_Pricing) — Black-Scholes, Monte Carlo, Binomial opsiyon fiyatlama ⭐851
- [DermanPapers](https://github.com/MarcosCarreira/DermanPapers) — Emanuel Derman'ın orijinal QF makalelerinin notebook replikasyonu ⭐530

---
## quant-mind
**Repo:** [LLMQuant/quant-mind](https://github.com/LLMQuant/quant-mind) | ★2,950
Agent-native açık kaynak quant araştırma ve bilgi çıkarımı sistemi. *[Aksiyon: GPT-6 Astra]*

---
## tradingview-mcp
**Repo:** [tradesdontlie/tradingview-mcp](https://github.com/tradesdontlie/tradingview-mcp) | ★6,339
TradingView grafik analizi MCP server — Claude Code ile TradingView bağlantısı. *[Aksiyon: GPT-6 Astra]*

---
## tradingview-optimizer
**Repo:** [Roboquant-AI/tradingview-optimizer](https://github.com/Roboquant-AI/tradingview-optimizer) | ★47
TradingView Pine Script strateji optimizasyon aracı, AI destekli parametre ayarlama ve backtest grid search. *[Aksiyon: GPT-6 Astra]*

- [MarS](https://github.com/microsoft/MarS) — Microsoft Research emir seviyesi piyasa simülasyon AI modeli ⭐1814

---

## Kas 2026 — Grok Bot Templates (Kullanıcı tarafından eklendi)

### cobusgreyling/grok-bot-templates
- **Repo:** https://github.com/cobusgreyling/grok-bot-templates
- **Açıklama:** Grok tabanlı trading bot template'leri — multi-asset sinyal, entry/exit kuralları, risk yönetimi şablonları.
- **Kullanım:** Astra multi-asset genişlemesi (ETH/XRP/SOL) için template referansı.
- **Tags:** grok, trading-bot, templates, multi-asset

### unicodef1wn/grokbot-field-notes
- **Repo:** https://github.com/unicodef1wn/grokbot-field-notes
- **Açıklama:** Grok bot saha notları — gerçek dünya uygulama deneyimleri, hata kayıtları, optimizasyon notları.
- **Kullanım:** Astra bot geliştirme sürecinde pratik referans.
- **Tags:** grok, trading-bot, field-notes, lessons-learned

### milind-soni/OpenMausBot
- **Repo:** https://github.com/milind-soni/OpenMausBot
- **Açıklama:** Açık kaynak trading bot — çoklu varlık desteği, sinyal üretimi, otomatik işlem yürütme.
- **Kullanım:** Astra için multi-asset mimari referansı; ETH/XRP/SOL ekleme için blueprint.
- **Tags:** trading-bot, multi-asset, open-source, automated-trading

### xai-org/grok-prompts
- **Repo:** https://github.com/xai-org/grok-prompts
- **Açıklama:** xAI resmi Grok prompt kütüphanesi — finans, analiz, karar destek prompt şablonları.
- **Kullanım:** Astra konsey promptlarını optimize etmek için; council üyelerine gönderilen prompt kalitesini artırmak.
- **Tags:** xai, grok, prompts, llm-prompting, finance-prompts

---

## 28 Eyl 2026 — Yeni Eklentiler (Polymarket + Quant Infra)

### brainbrick-trades/The-Quant-Trading-Vault
**Repo:** https://github.com/brainbrick-trades/The-Quant-Trading-Vault
**Stars:** N/A | **Açıklama:** 5,800+ halka açık quant trading stratejisi — spot, perps, grid, stat arb, market making, tam math + parametreler dahil. Tam codebase.
**Kullanım:** Astra için backtest kütüphanesi. Claude Opus 5.5 + AgentKit + Jev pipeline'ı için strateji seçim kaynak noktası.
**Tags:** algo-trading, backtest, market-making, stat-arb, grid-trading, strategies

### microsoft/SkillOpt
**Repo:** https://github.com/microsoft/SkillOpt
**Stars:** N/A | **Açıklama:** Microsoft'un agent skill optimizasyon framework'ü — LLM yeteneklerini optimize eder, TypeSafe/Jev entegrasyonuna benzer.
**Kullanım:** OCC'deki Jev skill implementasyonu için referans. Astra'nın signal scoring modülünü optimize etmek için.
**Tags:** llm-optimization, agent-skills, microsoft, jev-alternative

### questdb/questdb
**Repo:** https://github.com/questdb/questdb
**Stars:** 15,000+ | **Açıklama:** Milisaniye order book sorguları, milyonlarca satır/sn ingestion, native finans analitiği — yüksek frekanslı trading altyapısı için tasarlanmış time-series DB.
**Kullanım:** Astra için tick veri saklama. Gate.io/OKX WebSocket feed'ini QuestDB'ye yazıp millisecond sorgularla sinyal üret. Polymarket fiyat geçmişi için.
**Tags:** time-series-db, market-making, order-book, high-frequency-trading, finance

### jpmorganchase/python-training
**Repo:** https://github.com/jpmorganchase/python-training
**Stars:** 3,000+ | **Açıklama:** JPMorgan Chase'in resmi Python eğitim materyali — finans odaklı, pandas/numpy/scipy ile quant uygulamaları.
**Kullanım:** Astra'nın sinyal işleme ve veri analizi fonksiyonlarını test etmek için referans.
**Tags:** finance-python, jpmorgan, education, pandas, numpy

### vivek-v-rao/price-check
**Repo:** https://github.com/vivek-v-rao/price-check
**Stars:** N/A | **Açıklama:** Kripto fiyat kontrol ve karşılaştırma aracı — borsa fiyat arbitrajı tespiti.
**Kullanım:** Gate.io vs OKX fiyat arbitrajı tespiti, Astra için fiyat doğrulama katmanı.
**Tags:** price-check, crypto, arbitrage, exchange-comparison

---

## Polymarket Bot Mimarileri (Araştırma Notları)

### Quant Volatility Breakout (Polymarket BTC Up/Down 5m)
**Kaynak:** Dan KWPX / Polymarket araştırması (Sep 2026)
**Performans:** +$120,334 PnL / 71 gün (~$1,695/gün), ortalama $350/işlem

**Temel Algoritma:**
```python
# Volatility ratio
V = sigma_short / sigma_long  # V > 1 → agresif hareket

# Fair value estimation (Bayesian update)
def revise_probability(previous_probability, signal_multiplier):
    prior_odds = previous_probability / (1 - previous_probability)
    adjusted_odds = prior_odds * signal_multiplier
    return adjusted_odds / (1 + adjusted_odds)

# Tradable edge
edge = fair_value - avg_entry_price - execution_costs - safety_margin

# Fractional Kelly sizing
def fractional_kelly(win_prob, entry_price, fraction=0.20):
    net_odds = (1 - entry_price) / entry_price
    full_kelly = (net_odds * win_prob - (1-win_prob)) / net_odds
    return max(full_kelly * fraction, 0)
```

**5 Pozisyon Stratejisi:**
1. Dynamic Position Rotation (Up↔Down dinamik dönüşüm)
2. Temporal Arbitrage (Up+Down <$1 iken ayrı zamanlarda al)
3. Hedged Directional (260 Up / 235 Down → 25 net Long)
4. Multi-Market Inventory (BTC 5m + 15m + ETH + SOL aynı anda)
5. Near-Resolution Capture (98.7¢ al → $1'a resolve bekle)

**Kullanım:** Astra için Polymarket signal modülü. Gate 1 (Polymarket observation) için referans.

### TypeSafe System One Adapter (Jev'i Frontier Model'e Taşı)
**Repo:** https://github.com/typesafe-ai/system-one-adapter-python (v0.2.1, MIT)
**Açıklama:** Jev sorularını GPT, Claude veya Gemini'ye aynı schema ile gönder — maliyet/kalite karşılaştırması.
```python
# Claude ile Jev emülasyonu
from system_one_adapter import SystemOneAdapterClient
with SystemOneAdapterClient(
    structured_outputs=True,
    llm_answer_mode="probabilities",
    normalize_probabilities=True,
    n_retry_malformed_structure=2,
) as llm:
    b = llm.system_one(STATE, QUESTIONS, provider="anthropic", model="claude-haiku-4-5-20251001")
```
**Kullanım:** Ücretli Jev yerine Claude Haiku ile Jev skill'lerini emüle et. Astra'nın signal scoring'i için.

### TRENCHNET (Pump.fun Wallet Tracker — Opus + Jev + Graph)
**Konsept:** pump.fun en iyi trader'larını wallet-token graph ile izle, Jev ile pattern değerlendir, Opus ile rapor üret.
**Stack:** Opus 5.5 (trader profili + rapor) + Graph Theory (wallet-token ilişkileri) + Jev (dar karar soruları)
**Kullanım:** StockPulse'un memecoin modülü için, B2BLife'ın on-chain şirket izleme için referans mimari.

## Ekim 2026 — MCP + AI finans araçları

- [mcp-server-ccxt](https://github.com/lazy-geeek/mcp-server-ccxt) — CCXT'nin MCP sunucusu; Claude/Astra'dan doğrudan `get_price`, `get_ohlcv`, `place_order` çağrısı. Gate.io/OKX/Binance dahil. **Kullanım:** Astra döngüsünde exchange sorgusu; OCC market-analysis MCP entegrasyonu.
- [dexpaprika-mcp](https://github.com/dexpaprika/dexpaprika-mcp) — DexPaprika DEX analytics MCP sunucusu; on-chain token fiyat/hacim/likidite sorgulama, pool/swap geçmişi. **Kullanım:** OCC market-analysis DeFi veri akışı; B2BLife on-chain şirket izleme.
- [claudefi](https://github.com/xargsgrep/claudefi) — Claude ile finans analizi: portföy özeti, hisse analizi, haber özeti + öneri. Tool use + structured output. **Kullanım:** OCC AI analiz katmanı referansı; Astra konsey prompt tasarımı.
- [NVIDIA Nemotron-RL-Agentic-Finance-v1](https://huggingface.co/nvidia/Nemotron-RL-Agentic-Finance-v1) — NVIDIA finans ajanı RL ince-ayar modeli; piyasa analizi + karar için optimize. **Kullanım:** Astra konseyi 5. üye adayı (NIM API üzerinden); Gate sinyal doğrulama.

## Ekim 2026 — Hedge Fund AI Infrastructure

### QuantGPT (quantgpt.co)
- **URL:** https://quantgpt.co | **MCP:** https://terminal.quantgpt.co/mcp
- **Ne Yapar:** Hedge fund grade data (point-in-time fundamentals, 1998'den delisted dahil, FRED macro, kripto) + cloud backtesting + 175 strateji kütüphanesi + runner (Alpaca üzerinden 24/7 live). MCP ile Claude/ChatGPT/Gemini/Cursor'a bağlanıyor.
- **Fiyat:** $49-$149/ay | **Kullanım:** Astra için backtesting altyapısı — BTC 15m sinyal validasyonu + out-of-sample split. Survivorship bias ve look-ahead bias düzeltilmiş veri.
- **Astra Önerisi:** QuantGPT Pro MCP bağlantısı ile Gate 2 backtestleri burada çalıştırmak → kendi laptop/Hetzner'da hesaplamak yerine cloud compute kullanmak. OKX yerine Alpaca — US stocks/ETF için.

## 18 Aralık 2026 — Kronos yeniden değerlendirme (kod okundu)

- [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) — OHLCV mumları için temel model (mini 4,1M / small 24,7M / base 102M parametre açık; large kapalı), MPS desteği kodda var — **REF, canlı sinyalde kullanma**. ⭐50.1K · MIT. Son commit Nis 2026, small ağırlıkları Eyl 2025. README'nin kendi uyarısı: örnek hat üretime hazır değil, basit top-K backtest gösterim amaçlı; işlem maliyeti, kayma ve risk nötrleme kullanıcıya kalıyor.
  - **Yerel deneme (Kronos-small, BTCUSDT 1s mum, Mar–Ara 2026, 400 mum bağlam → 24 saat, 5 örnek ortalaması, 137 pencere):** 24. saat hatası %3,03; "fiyat değişmez" tahmini %1,67. Yön isabeti %48,2 (±8,4), korelasyon −0,11. 35 pencerelik CPU denemesinde de hata naif tahminden kötü (%2,73 / %1,70), yani sonuç MPS hatasına bağlı görünmüyor. Tek varlık, tek ayar, ince ayarsız; model ailesinin tümü için hüküm değil.

## 23 Aralık 2026 — X'te paylaşılan repolar: incelendi

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Not |
|---|---|---|---|---|---|
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | Olasılıksal ve düzeltilmiş Sharpe, Kelly gibi formüller | **REF** | 4.2K | MIT | Az işlemli bir sonucun şanstan ayırt edilip edilmediğini sınamak için |
| [YichengYang-Ethan/oracle3-prediction-market-agent](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) | Tahmin piyasası ajanı | **REF** | 643 | Apache-2.0 | Yalnız tasarım okuması; gerçek emir yetkisi verilmez |

## 23 Aralık 2026 — X paylaşımları ve haftalık öne çıkan skill'ler

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Not |
|---|---|---|---|---|---|
| [jarrodwatts/jev-trader](https://github.com/jarrodwatts/jev-trader) | Monad blok zincirinde Kuru MON-USDC emir defteri için blok başına karar veren Jev tabanlı piyasa yapıcı bot. | **REF** | 3,183 | MIT | REF — yalnızca araştırma/backtest/paper-trade; gerçek emir yetkisi verilmez (MIT · 2026-10) |
| [anthropics/financial-services](https://github.com/anthropics/financial-services) | Anthropic'in finansal araştırma, bilanço/değerleme analizi ve MCP bağlayıcıları içeren açık kaynak eklenti paketi. | **REF** | 42.2K | Apache-2.0 | REF — yalnızca araştırma/analiz amaçlı; gerçek emir yetkisi verilmez (Apache-2.0 · 2026-11) |
| [ginlix-ai/LangAlpha](https://github.com/ginlix-ai/LangAlpha) | Finansal piyasalar için Claude Code benzeri araştırma, analiz ve aracı kurum entegrasyonlu AI ajan çatısı. | **REF** | 2,436 | Apache-2.0 | REF — yalnızca araştırma/backtest/paper-trade; gerçek emir yetkisi verilmez (Apache-2.0 · 2026-12) |
| [microsoft/RD-Agent](https://github.com/microsoft/RD-Agent) | Microsoft'un faktör ve trading sinyallerini otomatik türetip sınayan AR-GE otomasyon çatısı. | **REF** | 15.9K | MIT | REF — yalnızca araştırma/backtest/paper-trade; gerçek emir yetkisi verilmez (MIT · 2026-12) |
| [krakenfx/kraken-cli](https://github.com/krakenfx/kraken-cli) | Kraken'ın hesapsız canlı fiyatlı paper-trade ve yerleşik MCP sunuculu terminal CLI aracı. | **REF** | 1,155 | MIT | REF — yalnızca araştırma/backtest/paper-trade; gerçek emir yetkisi verilmez (MIT · 2026-12) |
| [dgunning/edgartools](https://github.com/dgunning/edgartools) | SEC EDGAR bildirimlerini (10-K, 8-K, XBRL, içeriden alım-satım) Python'da ücretsiz okuma kütüphanesi. | **REF** | 3,015 | MIT | REF — yalnızca araştırma/veri analizi (MIT · 2026-12) |
| [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) | Alpaca'nın hisse, ETF, kripto ve opsiyon işlemleri ile piyasa verisi erişimi sağlayan resmi MCP sunucusu. | **REF** | 1,219 | MIT | REF — yalnızca araştırma/paper-trade; gerçek emir yetkisi verilmez (MIT · 2026-11) |
| [jesse-ai/jesse](https://github.com/jesse-ai/jesse) | İstatistiksel doğrulama ve backtest odaklı, Python ile yazılmış gelişmiş kripto trading bot çatısı. | **REF** | 8,941 | MIT | REF — yalnızca araştırma/backtest/paper-trade; gerçek emir yetkisi verilmez (MIT · 2026-12) |

## 24 Aralık 2026: OCC ve uygulamalar için değerlendirilen liste

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Not |
|---|---|---|---|---|---|
| [google/tf-quant-finance](https://github.com/google/tf-quant-finance) | TensorFlow ile finans hesapları | **ATLA** | 5,680 | Apache-2.0 | Opsiyon fiyatlama işimiz yok |

## 25 Aralık 2026: Antigravity araştırmasından gelen liste

Yıldız ve lisans GitHub’dan okundu; KUR yazmayanlar kurulmadı ve kodu denetlenmedi.

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Not |
|---|---|---|---|---|---|
| [gloom-sh/gloomberb](https://github.com/gloom-sh/gloomberb) | Terminalde açık kaynak piyasa araştırma ekranı | **REF** | 2,963 | MIT | Astra için veri ekranı örneği; yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [Mathieu2301/TickWire](https://github.com/Mathieu2301/TickWire) | TypeScript piyasa verisi, gösterge ve geriye dönük test araçları | **REF** | 6,200 | ISC | yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [LuxAlgo/PineTS](https://github.com/LuxAlgo/PineTS) | Pine Script göstergelerini Node.js ve tarayıcıda çalıştırma | **REF** | 1,089 | AGPL-3.0 | AGPL-3.0: kapalı kaynak ürüne giremez; yalnız yerel gösterge denemesi |
| [komako-workshop/digital-oracle](https://github.com/komako-workshop/digital-oracle) | Piyasa fiyatlarından makro görünüm çıkaran MCP sunucusu | **REF** | 1,119 | MIT | yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [brndnmtthws/thetagang](https://github.com/brndnmtthws/thetagang) | Interactive Brokers opsiyon botu | **ATLA** | 2,783 | AGPL-3.0 | Gerçek hesapta emir verir; AGPL-3.0 |
| [mnemox-ai/tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) | Ticaret ajanları için karar kaydı ve hafıza | **REF** | 1,486 | MIT | Karar günlüğü fikri Astra kâğıt denemesine uygun; yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [11charts/11charts-app](https://github.com/11charts/11charts-app) | Kripto için emir akışı ekranı | **ATLA** | 1,531 | özel ya da belirsiz | Standart açık lisans görünmüyor, masaüstü ikili dosyası; kaynak denetlenemeden kurulmaz |
| [fasiondog/hikyuu](https://github.com/fasiondog/hikyuu) | C++ ve Python ile hızlı strateji geriye dönük testi | **REF** | 3,887 | Apache-2.0 | yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [chrisleekr/binance-trading-bot](https://github.com/chrisleekr/binance-trading-bot) | Panelli Binance alım satım botu | **ATLA** | 5,646 | Apache-2.0 | Gerçek hesapta emir verir; borsa anahtarı ister |
| [OpenSourceRisk/Engine](https://github.com/OpenSourceRisk/Engine) | QuantLib tabanlı risk ve fiyatlama motoru | **ATLA** | 858 | özel ya da belirsiz | Kurumsal türev riski; bizde kullanım yeri yok |
| [visualHFT/VisualHFT](https://github.com/visualHFT/VisualHFT) | Emir defteri ve mikro yapı izleme ekranı | **ATLA** | 1,240 | Apache-2.0 | Windows/.NET ağırlıklı; Mac düzenimize uymuyor |
| [c9s/bbgo](https://github.com/c9s/bbgo) | Go ile kripto alım satım botu çatısı | **ATLA** | 1,688 | AGPL-3.0 | AGPL-3.0 ve gerçek emir odaklı |
| [thrasher-corp/gocryptotrader](https://github.com/thrasher-corp/gocryptotrader) | Çok borsalı Go alım satım çatısı | **REF** | 3,470 | MIT | Borsa bağdaştırıcısı örneği; yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [pmxt-dev/pmxt](https://github.com/pmxt-dev/pmxt) | Tahmin piyasaları için ortak API | **REF** | 2,250 | MIT | Salt okunur veri için incelenebilir; yalnız araştırma ve kâğıt üstünde deneme; gerçek emir yetkisi verilmez |
| [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) | OKX resmî MCP sunucusu | **ATLA** | 546 | MIT | Ajanı gerçek emir verebilen hesaba bağlar |

## 27 Aralık 2026 — Kripto Trading Bot, Skill ve Hugging Face Taraması

Yıldız, son push tarihi ve lisans bilgileri 27 Ara 2026'da GitHub ve Hugging Face API'leri üzerinden doğrulandı. Hiçbir repo/skill canlı Astra botuna veya `~/.claude/skills` dizinine otomatik kurulmadı.

### Tablo 1: GitHub Kripto Botları, Backtest & Quant Kütüphaneleri

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Son Push | Not |
|---|---|---|---|---|---|---|
| [nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | Rust çekirdekli, Python API'li kurumsal event-driven kripto/Polymarket trading ve backtest motoru | **REF** | 32,880 | LGPL-3.0 | 2026-12-27 | Excel'de kayıtlı; yalnız araştırma/backtest, gerçek emir yok |
| [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | NumPy/Numba tabanlı çok hızlı vektörel strateji backtest motoru | **REF** | 10,328 | Commons Clause v1.0 | 2026-12-24 | Ticari satış kısıtı var; yalnız kişisel araştırma/backtest |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Hafif Python strateji backtest kütüphanesi | **REF** | 9,528 | AGPL-3.0 | 2026-08-05 | AGPL-3.0: kapalı ürüne kopyalanmaz, yalnız yerel deney |
| [Drakkar-Software/OctoBot](https://github.com/Drakkar-Software/OctoBot) | Grid/DCA/AI destekli modüler açık kaynak Python kripto botu | **REF** | 7,077 | GPL-3.0 | 2026-12-22 | GPL-3.0: kod kopyalanmaz, yalnız mimari/paper incelemesi |
| [Superalgos/Superalgos](https://github.com/Superalgos/Superalgos) | Görsel strateji tasarımı, veri madenciliği ve paper-trade platformu | **REF** | 5,875 | Apache-2.0 | 2026-12-24 | Yalnız araştırma/paper-trade |
| [nkaz001/hftbacktest](https://github.com/nkaz001/hftbacktest) | L2/L3 emir defteri, kuyruk pozisyonu ve gecikme simülasyonlu kripto HFT/MM backtest motoru | **REF** | 5,282 | MIT | 2025-12-23 | Kayma/kuyruk gerçekçiliği için güçlü referans (son commit ~12 ay) |
| [pmorissette/bt](https://github.com/pmorissette/bt) | Ağaç yapılı modüler Python backtest ve çoklu strateji birleştirme kütüphanesi | **REF** | 3,075 | MIT | 2026-12-26 | `quant_desk.py` yanında çoklu varlık backtest kıyaslaması için |
| [skfolio/skfolio](https://github.com/skfolio/skfolio) | Scikit-learn uyumlu portföy risk optimizasyonu (CVaR, risk-parity, nested CV) | **KUR ADAYI** | 2,831 | BSD-3-Clause | 2026-12-26 | Multi-asset desk (BTC/ETH/XRP/SOL) ve RWA sepeti boyutlandırması için |
| [ProsusAI/finBERT](https://github.com/ProsusAI/finBERT) | Finansal metin duygu analizi (BERT) | **REF** | 2,326 | Apache-2.0 (kod) / CC-BY-NC-SA-4.0 (HF) | 2026-10-12 | HF ağırlıkları NC (ticari kısıtlı); yalnız araştırma |
| [enarjord/passivbot](https://github.com/enarjord/passivbot) | Gate.io, OKX, Binance, Bybit, Hyperliquid destekli grid/DCA/MM botu ve optimize edici | **REF** | 2,222 | Unlicense | 2026-12-24 | Gate.io desteği mevcut; yalnız backtest/mimari okuması, gerçek emir yetkisi verilmez |
| [mortada/fredapi](https://github.com/mortada/fredapi) | Ücretsiz FRED makro ekonomik veri Python istemcisi | **KUR ADAYI** | 1,713 | Apache-2.0 | 2026-01-28 | `crypto_regime_analyzer` yanına ABD likidite/faiz makro sinyali için |
| [warproxxx/poly-maker](https://github.com/warproxxx/poly-maker) | Polymarket iki yönlü market-making, volatilite/toksisite ve dry-run botu | **REF** | 1,559 | MIT | 2026-07-09 | Polymarket spread/toksisite ve dry-run tasarım okuması; gerçek emir yok |

### Tablo 2: Agent Skill Paketleri & Kripto MCP Sunucuları

| Repo | Ne işe yarar | Karar | ⭐ | Lisans | Son Push | Güvenlik / Hook Notu |
|---|---|---|---|---|---|---|
| [agiprolabs/claude-trading-skills](https://github.com/agiprolabs/claude-trading-skills) | 68 kripto, DeFi, quant ve prediction-market `SKILL.md` paketi (`prediction-market-strategy`, `exit-strategies`, `cointegration-analysis`, `correlation-analysis`, `feature-engineering`) | **REF / Seçili KUR adayı** | 659 | MIT | 2026-09-03 | `.claude-plugin` temiz (bash hook yok); DEX swap ve ücretli API (Birdeye/Helius) scriptleri dışlanarak yalnız salt-okunur analiz skill'leri seçilmeli |
| [Polymarket/agent-skills](https://github.com/Polymarket/agent-skills) | Polymarket resmi agent skill dokümantasyonu (`SKILL.md`, `order-patterns`, `market-data`, `websocket`, `ctf-operations`) | **REF** | 213 | Belirtilmemiş | 2026-02-19 | Saf Markdown (script/hook yok); lisans dosyası eksik olduğu için kopyalamadan referans |
| [byttrade-org/bytx-skills](https://github.com/byttrade-org/bytx-skills) | Kripto scanner, funding/OI, entry/exit, 10K Time Machine, risk kapısı skill seti (varsayılan paper) | **REF** | 81 | MIT | 2026-12-16 | `.claude-plugin` temiz (hook yok); `bytx` broker bağımlılığı incelenmeden kurulmaz |
| [kukapay/cryptopanic-mcp-server](https://github.com/kukapay/cryptopanic-mcp-server) | Kripto haber akışı MCP sunucusu | **REF** | 75 | MIT | 2025-12-09 | CryptoPanic API anahtarı/ücretsiz katman limiti gerekir |
| [narekgevorgyan/crypto-mcp-servers](https://github.com/narekgevorgyan/crypto-mcp-servers) | 100+ kripto, on-chain ve borsa MCP sunucusu dizini | **REF** | 15 | MIT | 2026-10-14 | Dizin referansı |

### Tablo 3: Hugging Face Modelleri (Yerel / Ücretsiz Deneme)

| Model | Görev | Karar | İndirme / Beğeni | Lisans | Not |
|---|---|---|---|---|---|
| [amazon/chronos-2](https://huggingface.co/amazon/chronos-2) | Time-series forecasting | **REF** | 9.32M / 529 | Apache-2.0 | Zero-shot zaman serisi temel modeli; BTC/ETH/XRP volatilite ve aralık tahmini (Kronos alternatifi) |
| [autogluon/chronos-bolt-small](https://huggingface.co/autogluon/chronos-bolt-small) | Time-series forecasting | **REF** | 4.47M / 38 | Apache-2.0 | Hafif ve hızlı zero-shot model; Mac/CPU yerel backtest dostu |
| [google/timesfm-2.5-200m-pytorch](https://huggingface.co/google/timesfm-2.5-200m-pytorch) | Time-series forecasting | **REF** | 1.54M / 284 | Apache-2.0 | 200M parametreli açık model (`timesfm-3.0` lisansı `other` olduğu için 2.5 tercih edilir) |
| [ElKulako/cryptobert](https://huggingface.co/ElKulako/cryptobert) | Text classification | **KUR ADAYI** | 239K / 201 | MIT | Kripto haber/sosyal metin duygu modeli (bullish/bearish/neutral); ücretsiz lokal çalışır |
| [mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis](https://huggingface.co/mrm8488/distilroberta-finetuned-financial-news-sentiment-analysis) | Text classification | **KUR ADAYI** | 62K / 481 | Apache-2.0 | `ProsusAI/finbert`'in CC-BY-NC-SA-4.0 kısıtına ticari kullanıma açık Apache-2.0 alternatif |
| [ProsusAI/finbert](https://huggingface.co/ProsusAI/finbert) | Text classification | **REF** | 2.50M / 1,318 | CC-BY-NC-SA-4.0 | Ticari olmayan araştırma; canlı/ticari ürüne girmez |

### Tablo 4: Elenen / Reddedilen Repolar (ATLA — Güvenlik / Arşiv / Ölü Bakım)

- `radioman/polymarket-arbitrage-trading-bot` (⭐673) — **ATLA (GÜVENLİK RİSKİ):** 2016'da `WebRtc.NET` olarak açılmış, "FLAT EARTH LICENSE" taşıyan ele geçirilmiş/dönüştürülmüş repo.
- `Polymarket/agents` (⭐3,818) ve `Polymarket/py-clob-client` (⭐1,226) — **ATLA:** Resmen arşivlenmiş (`archived=True`).
- `Polymarket/poly-market-maker` (⭐336) — **ATLA:** Son commit `2024-07-05` (>24 ay bakımsız).
- `matplotlib/mplfinance` (⭐4,497) — **ATLA:** Son commit `2024-08-08` (>24 ay bakımsız, `NOASSERTION`).
- `tarpboi/Prediction-Markets-Trading-Bot-Toolkits` (⭐573) ve `dexorynlabs/polymarket-trading-bots` (⭐318) — **ATLA:** Doğrulanmamış canlı cüzdan özel anahtarı isteyen execution botları.
