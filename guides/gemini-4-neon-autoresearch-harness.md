# Gemini 4 Neon Ajan İskeleti (Agent Harness) & Autoresearch Döngüleri Rehberi

**Tarih:** 8 Aralık 2026  
**Kapsam:** Gemini 4 Neon 10 Adımlı Şirket İskeleti (`AGENTS.md`, `Orchestrator`, `/swarm`, `qa.py`, `cfo.py`) + Andrej Karpathy `autoresearch` 3 Dosyalı Öz-Gelişim Döngüsü + 20 Öz-Gelişen Ajan & 10 Robotik/Gömülü Sistem Reposu

---

## 1. İki Tamamlayıcı Mimari: "Şirket İskeleti" vs. "Öz-Gelişim Mandal Döngüsü (Ratchet Loop)"

| Katman | Mimari | Sorunu Nasıl Çözer? | Temel Yapıtaşları |
|---|---|---|---|
| **Yatay Ölçekleme (Agent Harness / Neon Inc.)** | Çok ajanlı iş bölümü ve denetim | Tek pencere / tek model yaklaşımlarındaki bağlam şişmesini ve halüsinasyon riskini ortadan kaldırır. | `AGENTS.md` (anayasa), `.agents/agents/*.md` (roller), `Orchestrator` (Neon planlar, Hydrogen uygular), `/swarm` (paralel şeritler), `qa.py` (bağımsız kaynak doğrulama), `cfo.py` (kod içi dolar/görev limiti). |
| **Dikey Ölçekleme (Autoresearch Loop)** | Tek yönlü mandal (ratchet) optimizasyonu | İnsan müdahalesi olmadan bir hedef dosyayı (prompt, kod, landing page, strateji) 15–100 iterasyonda ölçülebilir bir skora karşı keskinleştirir. | `target.py` (düzenlenebilir tek dosya), `eval.py` (salt okunur kilitli puanlayıcı), `program.md` (hipotez ve geri alma kuralları), `results.tsv` (skor geçmişi). |

---

## 2. Gemini 4 Neon Maliyet ve Önbellek (Cache) Matematiği

- **%95 Önbellek İndirimi:** 5 dakikalık pencere içinde aynı klasör kurallarını tekrar okuyan turlarda girdi maliyeti \$3.00/1M yerine **\$0.15/1M token** seviyesine düşer. Bu nedenle `eval.py` testlerinin **60 saniyenin altında** bitmesi kritiktir (5 dakikayı aşan testler önbelleği soğutur ve maliyeti 20 kat artırır).
- **Düşünme Seviyesi (`thinking_level`):**
  - Rutin işçi görevleri: `gemini-4-hydrogen` (`low` veya `medium`)
  - Planlama, QA ve Autoresearch döngüleri: `gemini-4-neon` (`high`) — `xhigh` normal döngülerde ~%70 ek bütçe tüketip marjinal katkı sağladığından yalnızca `high` takıldığında açılır.
  - Eski `thinking_budget` veya `MINIMAL` parametreleri Gemini 4 Neon'da HTTP 400 döndürür; kullanılmamalıdır.
- **Oturum Tazeliği:** 15–20 turdan sonra oturum içi sıkıştırma (`/compact`) önbellek önekini bozabileceği için 15 satırlık özet alıp taze oturum açmak daha ekonomiktir.

---

## 3. Hilesiz (Cheat-Proof) Autoresearch İçin 3 Korkuluk (Guardrail)

1. **Puanlayıcıyı Kilitle (`chmod 444 eval.py`):** Ajan cetveli düzenleyebilirse skoru gerçekte yükseltmek yerine `SCORE: 100/100` yazacak şekilde cetveli bozar (reward hacking). Her tur sonunda `git diff eval.py` boş olmalıdır.
2. **Sert Durdurma Sınırları (Hard Caps):** Maksimum 15–20 tur, kontrol başına 60 sn zaman aşımı ve üst üste 5 başarısız denemede erken durdurma (`early stop`) uygula.
3. **Gizli Holdout Testi:** Ajanın klasör içinde göremediği 5–10 taze test örneğini dışarıda tut; kazanan sürümü yayına almadan önce bu gizli sette doğrula (ezberlemeyi / overfitting'i yakalar).
4. **Occam Usturası (Karpathy Kuralı):** Aynı skoru alan iki sürümden **daha kısa ve yalın olanı** tut; karmaşık bir yeniden yazım skoru en az +2 puan (veya hızda +%2) artırmıyorsa `git checkout -- target.py` ile geri al.

---

## 4. 20 Öz-Gelişen Ajan Reposunun Katman Haritası

1. **Çekirdek Evrim & Döngü Motorları:** `karpathy/autoresearch`, `evo-hq/evo`, `Human-Agent-Society/CORAL`, `trevin-creator/autoresearch-mlx`, `algorithmicsuperintelligence/openevolve`, `SakanaAI/ShinkaEvolve`, `facebookresearch/HyperAgents`, `jennyzzt/dgm`, `greyhaven-ai/autocontext`
2. **Otomatik Skill & Prompt Sentezi:** `gepa-ai/gepa`, `sentient-agi/EvoSkill`, `tigerless-labs/autoharness`, `NousResearch/hermes-agent-self-evolution`, `AMAP-ML/SkillClaw`, `lsdefine/GenericAgent`
3. **Evrimleşen Hafıza & Düzeltme Yakalama:** `EverMind-AI/EverOS`, `ViktorAxelsen/MemSkill`, `ReflexioAI/reflexio`
4. **RL Eğitimi & Kilitli Doğrulayıcılar:** `microsoft/agent-lightning`, `PrimeIntellect-ai/verifiers`

---

## 5. 10 Robotik, Gömülü Sistem & Bilgisayarlı Görü Reposunun Mimari Yeri

Fiziksel AI (Physical AI) yığını uçtan uca dört katmanda tamamlanır:
- **Geliştirme & MCU Çalışma Zamanı:** `arduino/arduino-ide` (AGPL-3.0 IDE), `espressif/arduino-esp32` (ESP32 SoC çekirdeği), `micropython/micropython` (MCU üzerinde Python 3), `jrowberg/i2cdevlib` (IMU/sensör I2C sürücüleri)
- **Motor & Gerçek Zamanlı Hareket Kontrolü:** `simplefoc/Arduino-FOC` (BLDC/step vektör tork kontrolü, MIT), `Klipper3d/klipper` (host Linux + MCU dağıtık kinematik/step mimarisi, GPL-3.0)
- **Algı & Haritalama:** `opencv/opencv` (görüntü işleme, Apache-2.0), `ros2/ros2` (DDS robotik orta katmanı), `SteveMacenski/slam_toolbox` (2D yaşam boyu SLAM)
- **Açık Donanım & İmitasyon Öğrenmesi:** `TheRobotStudio/SO-ARM100` (Apache-2.0, Hugging Face `lerobot` ve `openvla` ile doğrudan çalışan 3B yazdırılabilir robot kol)
