

# ✅ DGX Spark – Problems Encountered

## **1. Architecture / Compatibility**

* Attempted to run **x86_64 binaries** on **aarch64** DGX → incompatible.
* Pulled **Docker images (`linux/amd64`)** instead of **`linux/arm64`** → containers failed or GPU unavailable.
* Python libraries lacked **aarch64 wheels** → pip build failures.
* PyTorch complained:
  **“NVIDIA GB10 sm_121 not compatible with current PyTorch installation.”**

## **2. CUDA / PyTorch Issues**

* Installed PyTorch supported only up to **sm_90**, but **GB10 requires sm_121**.
* Missing ARM-specific **PyTorch + CUDA** build.
* NVIDIA RAG examples depend on **Llama-3 (x86)** → not runnable on ARM without rebuild.
* Ollama/OpenAI endpoints not reachable inside Docker (`host.docker.internal`).

## **3. Conda / Python Environment**

* Missing **aarch64 Miniconda** → pip falling back to slow source builds.
* Several dependencies had **no prebuilt ARM wheels** (SciPy, tokenizers, etc.).

## **4. OpenHands / Local LLM Problems**

* OpenHands defaulted to **OpenAI**, returning **missing API key** instead of using local LLM.
* Docker couldn’t reach host LLM server (`curl: Failed to connect host.docker.internal:11434`).
* Local LLM runtime (Ollama/LM Studio) not available or unsupported on ARM.
* OpenHands couldn’t detect local LLaMA model due to incompatible or missing ARM builds.

## **5. Docker Networking / GPU Access**

* GPU not visible in containers because of architecture mismatch.
* Linux Docker missing automatic `host.docker.internal` → required manual IP mapping.
* Some images required rebuild with:

  ```bash
  --platform=linux/arm64
  ```

## **6. Tooling / Ecosystem Gaps**

* Many upstream examples assume **x86_64**, not ARM:

  * RAG sample code
  * LoRA fine-tuning scripts
  * NVIDIA sample notebooks (still built for Llama-3 on x86)
* Forced to rebuild multiple AI tools for **aarch64**.

---

If you'd like, I can produce a **DGX Spark Setup Checklist** that avoids *all* these problems (correct conda, CUDA, PyTorch, Docker, OpenHands, and LLM config).
