# Bundled desktop app & GitHub releases (vision)

This page captures the **product and distribution vision** for a **single installable HealthWeave application**: everything needed to run the product locally is **inside the app** (or downloaded once into app support on first launch). Users do **not** install Docker, Ollama, or other tooling separately.

It complements:

- **[Local LLM Deployment](Local-LLM-Deployment)** — today’s developer workflow (Docker, LocalStack, host Ollama, separate frontend/backend terminals).
- **[HealthWeave Local-First Architecture](HealthWeave-Local-First-Architecture)** — strategic “data stays on device” positioning; the bundled app is one way to deliver that for desktop users without cloud inference.

---

## Problem this solves

The current local stack is powerful but **fragmented** for anyone who is not actively developing the repo:

- Multiple terminals (frontend, backend).
- Docker for AWS emulation (LocalStack).
- Ollama (or similar) running separately for inference.

That is normal for **engineering**, but it is **not** the same experience as a typical Mac or Windows app: one download, one icon, clear system requirements.

---

## Target experience

- **One branded app** (e.g. `HealthWeave.app` on macOS).
- **Embedded inference runtime** — same *class* of capability Ollama provides under the hood (native Metal/CUDA-backed inference, local HTTP API), but **shipped as part of HealthWeave**, not as a separate product the user installs.
- **One primary model** (or a small curated set), **bundled** with the installer or **downloaded on first run** into the app’s data directory — no manual `ollama pull`.
- **Same local API** the existing backend already expects for local-only inference (so the application contract stays stable while packaging changes).
- **No Docker** in the **end-user** story for this edition. Persistence for a fully local build would use **app-sandboxed storage** (files + local database) rather than requiring the user to run LocalStack.

> **Note:** Achieving “no Docker” for users implies a **local edition** of persistence (replace or bypass S3/Dynamo for that SKU). The current repo’s cloud-shaped stack remains valid for hosted or developer setups.

---

## Open source & GitHub Releases

The intended model aligns with common OSS desktop practice:

| Channel | Purpose |
|--------|---------|
| **GitHub repository** | Source code, issues, contributions |
| **GitHub Releases** | Versioned **installers** (per OS/arch) and optional **model assets** or first-run download manifests |

Users who want to **build from source** can; users who want **zero setup** download the release artifact and install like any other app.

---

## System requirements (to document per release)

Typical dimensions (exact numbers TBD per model and runtime):

- **OS** — e.g. macOS 13+ (Apple Silicon and/or Intel builds).
- **Architecture** — separate artifacts for **arm64** vs **x64** where needed.
- **RAM** — driven largely by model size and context window.
- **Disk** — model weights dominate; call out **installer size** vs **first-run download**.
- **GPU** — optional but strongly recommended (e.g. Apple Metal); document CPU-only fallback if offered.

This is **standard** for games, creative tools, and other desktop software; HealthWeave is not different in that respect.

---

## Licensing (code vs models)

- **Application source** can use an OSS license (e.g. MIT, Apache-2.0) as chosen by the project.
- **Bundled model weights** often have **their own license** (e.g. Llama family, community checkpoints). Releases should include:
  - **Clear attribution** and links to model cards.
  - A **THIRD_PARTY** or equivalent file listing embedded or downloadable models.

Open-sourcing the **code** does not automatically make every **model** redistributable under the same terms; both must be stated explicitly.

---

## Signing & distribution friction

- **Unsigned** OSS builds often trigger **Gatekeeper** warnings on macOS; document **“Open anyway”** or `xattr` steps, or invest in **signing + notarization** for smoother installs.
- **CI** (e.g. GitHub Actions) can produce release binaries on tag; **large models** may be shipped as **separate release assets** or **first-run download** to keep the main installer smaller.

---

## Relationship to “reskinning Ollama”

Ollama’s desktop app is a **full product** with its own release cadence and scope. The HealthWeave direction is **not** necessarily a fork of that UI, but **the same idea**: vendor a **native inference stack + weights + local API** inside **HealthWeave’s** shell (e.g. Tauri, Electron, or a minimal native host). That matches how many apps bundle runtimes without exposing them as separate installs.

---

## Next steps (engineering, when prioritized)

1. Define **HealthWeave Local** SKU: local persistence vs AWS-shaped backend.
2. Choose **packaging** (e.g. Tauri + embedded server + llama.cpp-compatible runtime).
3. Pin **one default model** and document **license + RAM/disk** in release notes.
4. Add **release workflow** (tag → build matrix → attach installers).

Until then, contributors should continue to use **[Local LLM Deployment](Local-LLM-Deployment)** for the multi-process local stack.

---

## See also

- [Local LLM Deployment](Local-LLM-Deployment)
- [Local LLM Selection Guide](Local-LLM-Selection-Guide)
- [HealthWeave Local-First Architecture](HealthWeave-Local-First-Architecture)
- [Runtime Architecture (Ports & Services)](Runtime-Architecture)
- [Deployment](Deployment)
