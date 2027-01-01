<div align="center">
  <img height="150" src="https://media.giphy.com/media/M9gbBd9nbDrOTu1Mqx/giphy.gif" alt="Person coding" />

  <h1>Dev Patel 👋</h1>

  <p>B.Tech CSE '29 · Nirma University, India</p>
  <p><b>AI Systems · ML Infrastructure · Open Source</b></p>

  <p>
    <a href="mailto:devnp2007@gmail.com">Email</a> ·
    <a href="https://www.linkedin.com/in/dev-patel-bb0a19206/">LinkedIn</a> ·
    <a href="https://x.com/devnp2007">X</a> ·
    <a href="https://substack.com/@devnp2007">Substack</a>
  </p>
</div>

---

### 👨‍💻 About

I'm a Computer Science undergraduate focused on understanding and improving the systems behind modern AI. My core interests center on LLM inference and serving systems (vLLM, SGLang), GPU computing and performance optimization (CUDA, Triton), ML frameworks and runtimes (PyTorch), and distributed training infrastructure. I'm building fundamentals in these areas through coursework, low-level profiling, and open-source contributions.

---

### 🔧 Currently Working On

* **LLM & VLM Inference in Rust (`kornia/kornia-rs`)** — Implementing Qwen3.5 vision/model inference components ([PR #2155](https://github.com/kornia/kornia-rs/pull/2155)): `vision_ops`, `layer_norm`, activation math (`erfc`), and fallible/allocation-safe buffer paths.
* **Core ML & Data Infrastructure** — Active open-source contributions across [`pytorch/pytorch`](https://github.com/pytorch/pytorch) ([PR #207357](https://github.com/pytorch/pytorch/pull/207357), [PR #196206](https://github.com/pytorch/pytorch/pull/196206)) and [`apache/airflow`](https://github.com/apache/airflow).
* **From-Scratch ML/DL (`deep-ml`)** — Implementing core deep learning primitives and algorithms from first principles.
* **Current Technical Focus** — LLM inference & serving internals, GPU performance (CUDA/Triton), ML compilers, and distributed AI systems.

---

### 🔧 Open Source

#### [kornia/kornia-rs](https://github.com/kornia/kornia-rs) — Rust · Computer Vision & Systems
<sub>[All PRs by @devnp2007](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3Adevnp2007)</sub>

- **`no_std` support:** Added `no_std` compatibility with optional `std` and `rand` features in `kornia-algebra` ([PR #1740](https://github.com/kornia/kornia-rs/pull/1740)).
- **Isolated `libm` parity & CI guards:** Built a `publish = false` `#![no_std]` workspace test crate verifying `SO2F32`, `SO3`, and `SE3` `exp`/`log` parity against `std` golden outputs, plus CI `cargo tree` `std`-leak checks ([PR #1759](https://github.com/kornia/kornia-rs/pull/1759)).
- **AArch64 SIMD performance:** Added an `aarch64` NEON fast path for `pyrdown_u8` via `wide` ([PR #1503](https://github.com/kornia/kornia-rs/pull/1503)).
- **VLM crate migration:** Ported `kornia-vlm` to `hf-hub` 1.0 and wrapped upstream hub errors ([PR #1595](https://github.com/kornia/kornia-rs/pull/1595)).
- **SemVer CI pipeline:** Built `cargo-semver-checks` CI checks to report public API breaks, flag removed publishable crates, and guard `workflow_dispatch` base-ref runs ([PR #1529](https://github.com/kornia/kornia-rs/pull/1529), [PR #1573](https://github.com/kornia/kornia-rs/pull/1573), [PR #1574](https://github.com/kornia/kornia-rs/pull/1574)).
- **Bug triage:** Reproduced and cross-tested `kornia-apriltag` across `DecodeTagsConfig::all()`, individual tag families, debug/release builds, and parameter sweeps on `aarch64-unknown-linux-gnu` ([#1743](https://github.com/kornia/kornia-rs/issues/1743)).

#### [apache/airflow](https://github.com/apache/airflow) — Python · TypeScript · Workflow Orchestration
<sub>[All PRs by @devnp2007](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Adevnp2007)</sub>

- **Trigger reliability (`Merged`):** Logged a warning when trigger `cleanup()` raises an exception instead of failing silently ([PR #77059](https://github.com/apache/airflow/pull/77059), [#77049](https://github.com/apache/airflow/issues/77049)).
- **Deadline callback recovery (`Open`):** Recover deadline callbacks whose single-use token was exchanged but that never started ([PR #79418](https://github.com/apache/airflow/pull/79418), [#76735](https://github.com/apache/airflow/issues/76735)).
- **Asset Deadlines (`Open`):** Added Asset Deadlines support across `task-sdk`, scheduler, and REST API ([PR #77023](https://github.com/apache/airflow/pull/77023), [#76997](https://github.com/apache/airflow/issues/76997)), plus a follow-up UI tab for producer contracts and consumer deadlines ([PR #77047](https://github.com/apache/airflow/pull/77047)).
- **Bug triage:** Root-cause analysis on downstream task clearing behavior ([#78689](https://github.com/apache/airflow/issues/78689)).

#### Other Merged Contributions
- **[alibaba/open-code-review](https://github.com/alibaba/open-code-review):** Fixed duplicate and overlapping inline review comments in incremental runs with IoU-based regression tests ([PR #1359](https://github.com/alibaba/open-code-review/pull/1359)).
- **[The-PR-Agent/pr-agent](https://github.com/The-PR-Agent/pr-agent):** Updated `lancedb` dependency constraints for Python 3.14 resolution ([PR #2983](https://github.com/The-PR-Agent/pr-agent/pull/2983)).

---

### 📂 Selected Repositories

- **[deep-ml](https://github.com/devnp2007/deep-ml)** — Machine learning and deep learning problem implementations.
- **[My_Leetcode_Solutions](https://github.com/devnp2007/My_Leetcode_Solutions)** — C++ solutions to data structures and algorithms problems.

---

### ⚙️ Stack

<sub>Technologies used in active contributions or current learning.</sub>

**Languages**  
![Rust](https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=c9d1d9) ![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=c9d1d9) ![C++](https://img.shields.io/badge/C%2B%2B-161b22?style=flat-square&logo=cplusplus&logoColor=c9d1d9)

**AI Systems**  
![PyTorch](https://img.shields.io/badge/PyTorch-161b22?style=flat-square&logo=pytorch&logoColor=c9d1d9) ![CUDA](https://img.shields.io/badge/CUDA-161b22?style=flat-square&logo=nvidia&logoColor=c9d1d9) ![vLLM](https://img.shields.io/badge/vLLM-161b22?style=flat-square)

**Infrastructure**  
![Linux](https://img.shields.io/badge/Linux-161b22?style=flat-square&logo=linux&logoColor=c9d1d9) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=c9d1d9) ![Docker](https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=c9d1d9) ![AWS](https://img.shields.io/badge/AWS-161b22?style=flat-square)

---

### 📚 Learning

- **[Deep Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/B8311AHD68UR)** — DeepLearning.AI (Completed)
- **[Machine Learning Specialization](https://www.coursera.org/account/accomplishments/specialization/YAF7G0HM322V)** — DeepLearning.AI & Stanford Online (Completed)


---

### 📫 Contact

[devnp2007@gmail.com](mailto:devnp2007@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dev-patel-bb0a19206/) · [X (@devnp2007)](https://x.com/devnp2007) · [Substack](https://substack.com/@devnp2007)
