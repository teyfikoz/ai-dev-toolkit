# NVIDIA NIM & NeMo Ekosistemi

NVIDIA'nın AI model deployment, inference ve retrieval altyapısı.

> **Not — NIM API Erişimi:** build.nvidia.com API'si Türkiye telefon numarasıyla doğrulama desteklemiyor.
> Alternatifler: **Groq** (ücretsiz, hızlı, Llama3/Mixtral, ülke kısıtı yok) veya **Together.AI**, **Fireworks.AI**.
> Öz-barındırma için aşağıdaki nim-anywhere/nim-deploy repoları GPU gerektiriyor.

| # | Repo | Stars | Ne İşe Yarar? | GitHub |
|---|------|-------|--------------|--------|
| 1 | **nim-anywhere** | 550 | NIM modellerini kendi altyapında barındırma: Docker Compose + GPU ortamı kurulum şablonları | [link](https://github.com/NVIDIA/nim-anywhere) |
| 2 | **nim-deploy** | 420 | NIM container'larını production'a dağıtma rehberleri (Docker, Helm, Kubernetes) | [link](https://github.com/NVIDIA/nim-deploy) |
| 3 | **k8s-nim-operator** | 340 | Kubernetes üzerinde NIM deployment'larını yöneten Kubernetes Operator | [link](https://github.com/NVIDIA/k8s-nim-operator) |
| 4 | **workbench-example-downloadable-nim** | 120 | NVIDIA AI Workbench ile yerel NIM indirme ve çalıştırma örneği | [link](https://github.com/NVIDIA/workbench-example-downloadable-nim) |
| 5 | **rag (AI Blueprints)** | 350 | NVIDIA NIM ile kurumsal RAG referans mimarisi — embedding + retrieval + generation pipeline | [link](https://github.com/NVIDIA-AI-Blueprints/rag) |
| 6 | **NeMo-Retriever** | 320 | NVIDIA NeMo tabanlı retrieval sistemi — dense + sparse hibrit arama, reranking | [link](https://github.com/NVIDIA/NeMo-Retriever) |
| 7 | **TensorRT-LLM** | 14151 | TensorRT LLM provides users with an easy-to-use Python API to define Large Language Models (LLMs) and supports state-of-the-art optimizations to perform inference efficiently on NVIDIA GPUs. TensorRT LLM also contains components to create Python and C++ runtimes that orchestrate the inference execution in a performant way. | [link](https://github.com/NVIDIA/TensorRT-LLM) |
| 8 | **PersonaPlex** | ~400 | NVIDIA PersonaPlex — büyük ölçekli yapay persona simülasyonu; kullanıcı davranış modeli, A/B test ve ürün araştırması. **Kullanım:** PersonaLite kullanıcı segment analizi, RoboCheckIn ICP modelleme. | [link](https://github.com/NVIDIA/personaplex) |

## 23 Aralık 2026 — NVIDIA Train/GPU & Science Tarama Notu (Apple M4 Max)

GitHub API doğrulaması (2026-12-23). Mevcut geliştirme makinesi Apple M4 Max (36 GB) olduğu için CUDA gerektiren aşağıdaki araçlar yerelde **Nexus eğitiminde kullanılmaz**; eğitim için Apple Silicon yerel `mlx-lm` veya `peft` + MPS tercih edilir.

| Repo | Stars | Son Push | Lisans | Karar | Gerekçe |
|---|---|---|---|---|---|
| [NVIDIA/Megatron-LM](https://github.com/NVIDIA/Megatron-LM) | 18,865 | 2026-12-23 | `NOASSERTION` (özel BSD-3 türevi) | **ATLA (M4 Max)** / **REF** | Çoklu NVIDIA GPU kümelerinde (CUDA/NCCL) dağıtık eğitim içindir. |
| [NVIDIA/cutlass](https://github.com/NVIDIA/cutlass) | 10,867 | 2026-12-22 | `NOASSERTION` (BSD-3 + EULA Python DSL) | **ATLA (M4 Max)** / **REF** | CUDA matris çekirdeği/C++ kernel mühendisliği; eğitim aracı değil. |
| [NVIDIA/TensorRT](https://github.com/NVIDIA/TensorRT) | 13,542 | 2026-12-22 | `Apache-2.0` | **ATLA (M4 Max)** / **REF** | Derin öğrenme çıkarım SDK'sı; yalnız NVIDIA GPU sunucular içindir. |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | 4,417 | 2026-12-23 | `Apache-2.0` | **ATLA (ürünler)** / **REF** | Fizik-AI vekil modelleri (CUDA). ScuPlan (deterministik dalış standartları) ve AeroTrain için uygun değil. |
