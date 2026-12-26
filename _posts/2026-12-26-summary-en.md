---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

{% raw %}
> From 15 items, 3 important content pieces were selected

---

**Technology News**
1. [vLLM v0.36.0 Adds FlashAttention 4 Native FP8-KV and Qwen4 MoE Support](#item-tech-news-1) ⭐️ 7.0/10
2. [Freenet 1.0 Released with Redesigned Rust and WebAssembly Architecture](#item-tech-news-2) ⭐️ 7.0/10
3. [NixOS User Discovers Backdoor Disguised as Systemd Update Service](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 Adds FlashAttention 4 Native FP8-KV and Qwen4 MoE Support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM version 0.36.0 ships native FP8-KV cache attention on NVIDIA Hopper GPUs via FlashAttention 4 integration, alongside new attention backends including CAKE \(FlashInfer Cake FMHA\) and Intel's XPU\_ATTN backend. The release adds model architecture support for Qwen4 MoE across NVIDIA, AMD ROCm, and Intel XPU platforms, as well as Molmo3 multimodal and Amazon-FMR Ergo. Key performance additions include specialized GLM-5.3-Flash decode kernels yielding up to 12% higher end-to-end throughput on Hopper and a fast Triton top-k/top-p sampler.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is an open-source, high-throughput LLM serving engine designed to optimize memory efficiency and latency through specialized GPU kernels and dynamic cache management. High-performance inference workloads increasingly rely on lower-precision KV cache formats, such as FP8 and NVFP4, to fit larger context windows and model weights onto modern accelerator hardware.

**「Impact」** Developers running vLLM on Hopper-architecture GPUs can reduce memory footprint using native FP8-KV attention with FlashAttention 4 without relying on custom wrapper implementations.

**Tags**: `#vLLM`, `#LLM Inference`, `#Open Source`, `#Machine Learning Infrastructure`, `#GPU Acceleration`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 Released with Redesigned Rust and WebAssembly Architecture](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released, debuting a complete architectural redesign built on Rust and WebAssembly for decentralized networking. Designed by project founder Ian Clarke, the 1.0 release transitions the platform away from its legacy foundation to execute WebAssembly-based applications and decentralized state management. The update is delivered as a fresh Rust-based implementation.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** The original Java-based Freenet project, first released in the early 2000s, was renamed Hyphanet. Founder Ian Clarke then reassigned the Freenet name to his next-generation decentralized network architecture project, which was previously known as Locutus.

**「Impact」** macOS users face process persistence issues with the current build, as terminating the desktop application or executing service uninstallation commands leaves background peer-serving processes and root-owned symlinks that require manual removal.

**「Community Discussion」** Commenters debated the project's strategic focus, with one user arguing that strong anonymity is necessary for a decentralized network to provide a clear alternative to the standard internet. Another participant pointed out that Freenet's custom WebAssembly application binary interface \(ABI\) adds friction for toolchain developers attempting to support host environments automatically.

**Tags**: `#open-source`, `#decentralization`, `#rust`, `#webassembly`, `#networking`

---

<a id="item-tech-news-3"></a>
### [NixOS User Discovers Backdoor Disguised as Systemd Update Service](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

A NixOS user reported discovering a malicious statically linked Go binary operating as a backdoor on their system, disguised as a systemd "nix-update" service. While the payload mimicked a legitimate system update utility, available analysis indicates the malware is not unique to NixOS and likely infected the machine via an untrusted third-party installation script or package rather than official distribution channels.

hackernews · aendruk · Dec 25, 14:59 · [Discussion](https://news.ycombinator.com/item?id=51050196)

**「Background」** NixOS is a Linux distribution built around the Nix package manager, which isolates system binaries within a declarative Nix store to maintain reproducible and auditable environments. Forum reports indicate that malicious services can still be introduced if users execute arbitrary external binaries or scripts outside of the managed store pipeline.

**「Community Discussion」** Discourse participants noted that statically linked Go malware poses a cross-distro threat to Linux systems, attributing such infections to risky habits like piping unverified web scripts into shell installers. Commenters also discussed preventative configurations, such as restricting binary execution exclusively to paths within the Nix store.

<details><summary>References</summary>
<ul>
<li><a href="https://note.com/mandalay/n/nadb10dee8417?hl=en">A backdoor was lurking in the &quot;supposedly secure&quot; NixOS. PC ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#nixos`, `#linux`, `#malware`, `#software-security`

---
{% endraw %}
