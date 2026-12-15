# 🔊 Perceptual Audio Injection: Bypassing Multimodal Guardrails via Signal Modulation

> **TL;DR:** An investigation into the vulnerability of Multimodal LLMs (MLLMs) to hidden prompt injections embedded within audio streams. This research demonstrates how to bypass standard DSP-based defenses (codecs, noise suppression, frequency filtering) by modulating the carrier signal itself, alongside an analysis of the cost asymmetry between attack and defense.

---

## 🎯 Problem Statement

Modern multimodal models process audio not as discrete text, but as a continuous tensor (Mel-spectrogram) projected directly into the transformer's embedding space.

Standard defense mechanisms (Input Sanitization) assume that adversarial attacks rely on high-frequency gradient noise ($\delta$-perturbations), which can be easily disrupted via lossy compression (Opus/MP3), resampling, or randomized smoothing.

**Hypothesis:** Instead of superimposing parasitic noise onto an audio track, an attacker can alter **the modulation of the carrier signal itself** (formants, amplitude envelope, phase shifts). To the human ear and psychoacoustic codecs, the audio remains perceptually unchanged (e.g., a sustained vowel "A"), yet at the Short-Time Fourier Transform (STFT) and Mel-filterbank level, it forms a valid pattern corresponding to malicious tokens.

---

## ⚡ Attack Mechanics & Defense Bypass

1. **Perceptual Aliasing (Feature Collision):** Modulating the carrier wave so that the audible phoneme is preserved while the feature matrix fed into the audio encoder shifts toward the target payload embeddings.
2. **Resilience Against DSP Sanitization:** 
   * **Lossy Compression:** Psychoacoustic codecs interpret the modulation as natural vocal characteristics (timbre, vibrato) and preserve it during encoding.
   * **Filtering & Smoothing:** Randomized smoothing and low-pass filters fail to destroy the underlying carrier structure without completely degrading speech intelligibility.
3. **Differential Parsing:** Exploiting discrepancies between how a lightweight front-end ASR filter transcribes the signal versus how the target MLLM's native audio encoder decodes the latent features.

---

## 💸 The Cost Asymmetry of Defense

Attempting to mitigate this attack vector directly at the audio ingestion layer renders production pipelines economically unviable:

| Audio-Level Defense Mechanism | Effectiveness vs. Modulation | Infrastructure & UX Impact |
| :--- | :---: | :--- |
| **DSP Filtering** (codecs, noise, low-pass) | ❌ Low | Minimal overhead, easily bypassed |
| **Cross-ASR Consensus** (ensemble of 2–3 models) | ⚠️ Medium | **2x–3x GPU compute cost**, increased latency |
| **Audio → Text → Audio** (full TTS re-synthesis) | ✅ High | Destroys native paralinguistics (emotion/tone), high latency |

**Takeaway:** Sanitizing raw incoming audio streams to guarantee cryptographic-grade safety is too expensive to scale in real-time systems.

---

## 🛡️ Recommended Defense Architecture (Shift to Action Control)

Rather than attempting to sanitize untrusted multimodal inputs, security controls must be shifted toward **privilege management and action validation**:

* **Zero Trust for Modalities:** Treat all external audio/video inputs strictly as `Untrusted Data`, revoking their ability to directly trigger privileged actions (Function Calling / Tool Use).
* **Outbound Guardrails (Intent Validation):** Apply deterministic rules and lightweight text classifiers to inspect *outgoing* model actions (JSON schemas, API calls) after context processing, rather than inspecting raw incoming audio.
* **Human-in-the-Loop / Out-of-Band Confirmation:** Require explicit user confirmation for high-impact operations through an isolated, deterministic channel (e.g., a UI trigger) outside the LLM's control plane.

---

## 📂 Repository Structure

* `/src` — Scripts for generating modulated audio payloads and running the evaluation harness.
* `/samples` — Baseline and modulated audio samples (pre- and post-codec compression).
* `/mitigation` — Reference pipeline demonstrating data/control plane separation.

---

## ⚠️ Disclaimer
The materials in this repository are provided strictly for educational purposes and authorized security research (AI Red Teaming).
