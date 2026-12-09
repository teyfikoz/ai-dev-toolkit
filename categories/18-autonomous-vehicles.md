# Otonom Araçlar & Sürücüsüz Sistemler

| # | Repo | Stars | Ne İşe Yarar? | GitHub |
|---|------|-------|--------------|--------|
| 1 | **openpilot** | 50,000 | 300+ araca gelişmiş sürücü asistanı ekleyen açık kaynak OS — sadece kamera (LiDAR yok), Tesla vision yaklaşımı. MIT lisans. | [link](https://github.com/commaai/openpilot) |
| 2 | **apollo** | 10,000 | Baidu açık kaynak tam otonom sürüş platformu — sensör füzyonu, yol planlama, kontrol. Apollo 9.0: AI-Native mimari. | [link](https://github.com/ApolloAuto/apollo) |
| 3 | **autoware** | 4,000 | Toyota destekli açık kaynak otonom sürüş yığını — ROS2 tabanlı. Gerçek araçlarda test edildi, Tier IV şirketi geliştiriyor. | [link](https://github.com/autowarefoundation/autoware) |
| 4 | **awesome-autonomous-vehicles** | 2,000 | Otonom araç kaynakları küratörlü listesi — dataset, sensör, planlama, makale ve şirket rehberi. | [link](https://github.com/manfreddiaz/awesome-autonomous-vehicles) |


## Ekim 2026 — toplu ekleme (içerik/RAG/güvenlik araçları)

- [lerobot](https://github.com/huggingface/lerobot) — Gerçek dünya robotik için uçtan uca öğrenme kütüphanesi. ⭐28201 · **Kullanım:** Portföyde robotik ürün yok; araştırma/gelecek fikir.
- [openvla](https://github.com/openvla/openvla) — Açık kaynak vision-language-action robot politika modeli. ⭐7162 · **Kullanım:** Portföyde robotik yok; araştırma amaçlı.


## 8 Aralık 2026 — Robotik, ROS 2, SLAM & Açık Donanım (Physical AI)

- [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) — Fırçasız DC (BLDC) ve step motorlar için yüksek hassasiyetli Field Oriented Control (FOC / vektör tork-konum kontrolü) algoritması kütüphanesi. (Lisans: `MIT`) ⭐3153 · **Kullanım:** Robot kol eklemleri, gimbal ve sessiz hassas aktüatör kontrolü için temel motor sürüş katmanı (MIT lisanslı).
- [Klipper3d/klipper](https://github.com/Klipper3d/klipper) — Yüksek hızlı 3B yazıcı hareket kontrol firmware'i — ağır kinematik ve titreşim telafisini host Linux üzerinde, hassas zamanlamayı MCU'da çalıştırır. (Lisans: `GPL-3.0`) ⭐12137 · **Kullanım:** SO-ARM100 gibi açık donanım parçalarının hızlı 3B üretimi ve host+MCU dağıtık gerçek zamanlı motor kontrol mimarisi referansı (GPL-3.0).
- [ros2/ros2](https://github.com/ros2/ros2) — Robot Operating System 2 (ROS 2) — DDS tabanlı gerçek zamanlı düğüm haberleşmesi, sensör-aktüatör orkestrasyonu ve endüstriyel robotik orta katmanı. (Lisans: `NOASSERTION`) ⭐6413 · **Kullanım:** Fiziksel AI ve robotik yığınının omurgası; Antigravity Robotics eklentisi ve sim2real iş akışlarıyla doğrudan uyumlu.
- [SteveMacenski/slam_toolbox](https://github.com/SteveMacenski/slam_toolbox) — ROS 2 Nav2 ekosisteminin standart 2D SLAM paketi — büyük ölçekli iç mekanlarda eşzamanlı haritalama, konumlandırma ve ömür boyu harita güncelleme. (Lisans: `LGPL-2.1`) ⭐2765 · **Kullanım:** Otonom mobil robot (AMR) navigasyon ve haritalama katmanı referansı (LGPL-2.1).
- [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) — Standard Open Arm 100 — düşük maliyetli, 3B yazdırılabilir açık kaynak robot kol donanım tasarımı; Hugging Face LeRobot ile tam entegre. (Lisans: `Apache-2.0`) ⭐8378 · **Kullanım:** Toolkit'teki lerobot ve openvla kayıtlarını tamamlayan fiziksel imitasyon öğrenmesi (leader-follower) donanım standardı (Apache-2.0).
